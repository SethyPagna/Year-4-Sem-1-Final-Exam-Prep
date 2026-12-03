# Lec 09 — Game AI

> **Built from:** all 110 slides of "Lecture 9 - AI.pdf" (text and pictures), plus "Lab W11 - Navigation-1.pdf" (52 pages, Unity) and "Lab W12 - Unreal Lab - Animation and Simple AI" Part I (26 pages) and Part II (95 pages).
> **Exam weight:** medium to high. Game AI has not had its own long question in the three past papers, which makes it a strong candidate for a new one, and it feeds the MCQ section. The lecture is full of things the examiner likes to ask for: an algorithm to run by hand (Dijkstra, A*), diagrams to draw (FSM, behaviour tree, sight cone, NavMesh), and "which technique would you use and why".

---

## Easy lesson — read this first

> **How to use this note.** Read this easy lesson first (about 20 to 30 minutes). It explains the whole lecture in simple words. Then read the detailed Parts below it. If a word is new, look it up in `0b - Glossary.md`. If the maths is new, read `0a - Basics From Zero.md` first.

### 1. The big picture

A game needs characters that act. Guards must notice you, enemies must chase you, and soldiers must walk around walls. **Game AI** (artificial intelligence) is the code that does this. Its goal is not to win. Its goal is to look smart enough to make the game fun.

Think of a game master in a board game. The master does not crush the players. The master gives a challenge and lets them win in the end.

The lecture covers decision making ("when to do what"), pathfinding ("how to go where"), strategy maps for armies, and why the strongest AI is the wrong tool.

```
   SENSE  ->  THINK  ->  ACT                (the loop every character runs)
   see/hear   rules, FSM, trees,            move, attack
              utility, GOAP                    |
                                               v
                          PATHFINDING: grid -> Dijkstra -> A* -> NavMesh -> flow field
   STRATEGY: influence maps tell the AI where to attack, defend and expand
```

### 2. What you need before you start

- Coordinates (a cell is a pair like (3, 3)): `0a - Basics From Zero.md`, section 2.
- Vectors and the dot product (one number saying how much two arrows point the same way): sections 3 and 5. Only the sight cone needs them.
- Reading pseudo-code: section 11. Reading symbols such as I₊ and I₋: section 10.
- All other calculations use adding and comparing small whole numbers.

### 3. The ideas, one at a time

**Idea 1: Game AI is for fun, not for winning**

A computer can beat the best human at the board game Go. That is not what a game wants. A game wants an enemy that looks clever and can lose. The lecture gives three reasons not to use a very strong AI. Memory hook **F-D-C**:

- **F**un: an enemy that always wins is frustrating.
- **D**esignable: a designer must be able to say "this guard notices you after two seconds" and get exactly that.
- **C**ost: a powerful AI is expensive. The lecture's example is an indie game that paid over $1,000 a day to cloud AI services.

The official words are **game AI** (behaviour that looks smart and supports gameplay) and **designable** (a designer can tune and predict it).

In the exam: "Should a studio use AlphaGo (the Go-winning AI) or an LLM (a large language model, a chatbot AI) for its enemies?" Answer with fun, designable, cost.
Full detail: Part 1 below.

**Idea 2: Every character runs Sense, Think, Act**

When you cross a road you look (sense), decide (think) and walk or wait (act). A game character does this every frame (one picture update). The official words are **Sense-Think-Act**.

- **Sense** reads the game state: "is the player near?"
- **Think** chooses an option: "chase or shoot?"
- **Act** changes the game: "move to the player".

Parts of the lecture fit in these three boxes. Rules, state machines, trees, utility and GOAP are ways to **Think**. Pathfinding serves **Act**.

In the exam: "Describe the AI of an enemy as Sense-Think-Act." Name a technique for each box.
Full detail: Part 2 below.

**Idea 3: Seeing and hearing**

A guard does not see through walls or behind its back. The game gives it a wedge of vision, like a torch beam. The official word is **sight cone**. A target is seen when three tests pass, cheapest first:

1. **Range**: the target is closer than the view distance R.
2. **Angle**: the target is inside the wedge. We compare the dot product f · d̂ with cos(half the field of view). Here f is the guard's forward arrow and d̂ is the arrow to the target, shrunk to length 1.
3. **Line of sight**: a **ray cast** (an invisible laser line) from the guard reaches the target with no wall in the way.

Tiny example from the note: guard at G = (2, 0, 3), facing f = (0, 0, 1), field of view 90°, so half-angle 45°, R = 10. Player at P = (5, 0, 7).

```
d    = P − G = (3, 0, 4)
|d|  = √(3² + 0² + 4²) = 5          5 ≤ 10, range passes
d̂    = (0.6, 0, 0.8)
f · d̂ = 0·0.6 + 0·0 + 1·0.8 = 0.8
cos 45° = 0.7071                    0.8 ≥ 0.7071, angle passes
```

Last, cast the ray. If the first thing it hits is the player, the player is **seen**. Hearing is simpler: the game measures the walking distance through doorways and says "heard" if it is short enough.

In the exam: "Can the guard see the player?" Do range, angle and ray cast in that order.
Full detail: Part 2 below.

**Idea 4: Rule-based AI is a list of if-else lines**

The simplest brain is a list: "If I see an enemy, chase. If my health is low, retreat. Otherwise wander." The official word is **rule-based AI**. The computer checks the lines from the top. The first true rule wins, so **the order is the priority**.

Tiny example: the NPC (a computer-controlled character) sees an enemy and has low health. With "chase" first, it chases. With "retreat" first, it retreats. Swapping two lines changes the character. The weakness: it has no memory and it becomes a tangle when you add many rules.

In the exam: "What does the order of the statements mean?" It means priority.
Full detail: Part 3 below (3.1).

**Idea 5: A finite state machine remembers what it is doing**

Think of a traffic light: it is in one state at a time and a condition moves it to the next. The official word is **finite state machine (FSM)**. The slide says: "A node is a state and an edge is a condition." A **node** is a box. An **edge** is an arrow between boxes.

Tiny example: a Pac-Man ghost has states Roam (the **initial state**), Chase and Evade. If it sees Pac-Man, it moves to Chase. If Pac-Man eats a power pellet (`blue` is true), it moves to Evade. Each tick (one update step) it checks `blue` first, then `seePlayer`.

Two problems and one fix. **State explosion**: each new yes/no feature can double the states and multiply the arrows (N times as many states). **Hierarchical FSM** puts a small FSM inside one big state, so a shared arrow is drawn once.

In the exam: "Draw an FSM for a guard." Mark the initial state and write a condition on every arrow.
Full detail: Part 3 below (3.2 to 3.5).

**Idea 6: A decision tree asks questions and ends in an action**

A decision tree is a flowchart. You start at the top, answer a question, follow a branch and keep going until you reach an answer. A question box is a **decision node**. An answer is a **leaf node**. Each question is about an **attribute** (a current fact).

Tiny example: is the bot dead? If yes, Spawn (the bot appears again in the game). If no, does it see an enemy? If yes and its health is low, Retreat. If yes and its health is fine, Attack. The lecture's full tree replaces a messy nine-state FSM with five questions and six leaves. It has no memory: it starts at the top again every time.

In the exam: "Draw the decision tree for these four facts." Do not mix it up with a behaviour tree.
Full detail: Part 4 below.

**Idea 7: A behaviour tree runs tasks in order**

A behaviour tree is like a to-do list with back-up plans. The computer visits the tree from the root, left to right. Every node reports **success** or **failure** to its parent. There are four kinds of node:

- **Rule** (condition): checks a fact. It changes nothing.
- **Action**: does something, such as "One Hand Grasp".
- **Sequence** (symbol →): do the children in order. It fails at the first failure. Think AND, a checklist.
- **Selector** (symbol ?, also called **fallback**): try the children in order. It succeeds at the first success. Think OR, plan A else plan B.

Tiny example: Sequence[ Selector[ rule "has key", action "find key" ], action "open door" ]. If the rule is true, "find key" is skipped and the door opens. Left children have higher priority. A **blackboard** is the tree's memory (facts such as SeeingPlayer). A **decorator** gates a branch ("only run if SeeingPlayer is set").

In the exam: "Compare FSM and behaviour tree." In a behaviour tree, adding a behaviour adds one branch. In an FSM it adds a state and many arrows.
Full detail: Part 5 below.

**Idea 8: A utility system gives each task a score**

A Sim in *The Sims* can do dozens of things. A tree with one branch per task would be huge. A **utility system** gives each task a number (the **utility score**) that says how much the character wants it now. The score comes from current needs, personality and the designer.

Tiny example from the slide: toilet 9, shower 7, bed 6, talk 5, fun 4. The sum is 31.

```
Pick the highest:        Use toilet (9).
Score as probability:    toilet 9/31 = 0.290, shower 7/31 = 0.226, bed 6/31 = 0.194,
                         talk 5/31 = 0.161, fun 4/31 = 0.129
```

Using probability keeps Sims varied.

In the exam: "How does the NPC in The Sims pick what to do?" Score every task, then pick the best or use the scores as chances.
Full detail: Part 6 below.

**Idea 9: GOAP lets the character make its own plan**

In an FSM or tree, the developer writes which action follows which. In **GOAP** (goal-oriented action planning) the developer lists only the goal and the actions. A **planner** finds the order. Compare it to a satnav: you give the destination, and it finds the route.

- **Goal**: the world state you want.
- **Action**: a step with **preconditions** (what must be true before) and **effects** (what changes).
- **Plan**: the chain of actions.

In the planning graph a **world state** is a node and an **action** is an edge. A* (Idea 12) chooses the sequence.

Tiny example: the goal is "enemy dead". Attack needs a drawn, loaded weapon. Reload needs a drawn weapon. Working backward gives Draw Weapon → Reload Weapon → Attack.

In the exam: "The NPC must plan its own sequence of actions." Answer GOAP, and name goal, action, precondition, effect.
Full detail: Part 11 below.

**Idea 10: Pathfinding turns the map into a graph**

Pathfinding means finding a route from A to B around obstacles. First cut the map into square **cells**. Each cell is a **node**. Each allowed step to a neighbour is an **edge** with a cost. This is a **graph**, and finding a route is a **state space search**.

The lecture's costs, which you must use exactly:

```
straight step (up, down, left, right)   costs 10
diagonal step                           costs 14   (10 × √2 = 14.14, rounded)
```

One more rule: a diagonal step may not cut the corner of a blocked cell.

**Depth-first search (DFS)** always continues from the newest cell, so finding the target is "a matter of luck". **Breadth-first search (BFS)** (extra) explores in rings and is shortest only when every step costs the same.

In the exam: "Why not use DFS?" It depends on luck and is usually not shortest.
Full detail: Part 7 below.

**Idea 11: Dijkstra's algorithm radiates outward**

**Dijkstra's algorithm** is like BFS with costs. It keeps, for each cell, the cheapest known cost **D** from the start. Rules:

1. Start cell D = 0. Every other cell D = ∞ (not reached yet).
2. Take the unvisited cell with the smallest D (the current cell). If it is the target, stop.
3. For each neighbour, try D(current) + step cost. If smaller than the neighbour's D, store it and remember the parent. Go to 2.

Do not stop when the target is first seen. Stop when it becomes the current cell. Here is a tiny grid (columns 1 to 3, rows 1 to 3; `#` is a wall; cell names are (column, row)). A = (1, 2), B = (3, 2). I checked the trace with a short Python program using the lecture's rules, taking the most recently added cell on a tie.

```
       col   1   2   3
     row 1   .   .   .
     row 2   A   #   B
     row 3   .   .   .
```

| Step | Current (D) | What it adds |
|---|---|---|
| 1 | A (0) | (1,1) = 10 and (1,3) = 10. The diagonals (2,1) and (2,3) are refused: they cut the corner of the wall |
| 2 | (1,3) (10) | (2,3) = 20 |
| 3 | (1,1) (10) | (2,1) = 20 |
| 4 | (2,1) (20) | (3,1) = 30. The diagonal to B is refused (corner of the wall) |
| 5 | (2,3) (20) | (3,3) = 30 |
| 6 | (3,3) (30) | B = 40 |
| 7 | (3,1) (30) | B would be 40 again: no change |
| 8 | B (40) | B is the target: stop |

Path (follow the parents back): A → (1,3) → (2,3) → (3,3) → B. Cost 10 + 10 + 10 + 10 = 40. Dijkstra expanded 8 cells. It always finds the shortest path, but it searches in every direction (a growing circle), so it is slower.

In the exam: "Show the steps of Dijkstra." Write a table of current cell, new D values and updates.
Full detail: Part 8 below.

**Idea 12: A* adds a guess to point at the target**

When you walk to a building, you do not explore every street. You head toward it. **A\*** (say "A star") does this. It uses a **heuristic H**: a quick guess of the remaining cost to the target. Three numbers per cell:

- **g** = exact cost from the start (the same as Dijkstra's D).
- **h** = guess to the target. The lecture uses the **Manhattan distance** × 10: h = 10 × (columns to B + rows to B). No diagonals, and walls are ignored.
- **f** = g + h. A* expands the cell with the smallest f. On a tie, take the **most recently added** cell.

The **Euclidean distance** is the straight-line distance: 10 × √(dx² + dy²).

Same tiny grid as above. h(A) = 10 × (2 + 0) = 20.

| Step | Current (g, h, f) | What it adds |
|---|---|---|
| 1 | A (0, 20, 20) | (1,1): g10 h30 f40. (1,3): g10 h30 f40. Diagonals refused |
| 2 | (1,3) (10, 30, 40), the newest of the tie | (2,3): g20 h20 f40 |
| 3 | (2,3) (20, 20, 40) | (3,3): g30 h10 f40. The diagonal to B is refused |
| 4 | (3,3) (30, 10, 40) | B: g40 h0 f40 |
| 5 | B (40, 0, 40) | Target: stop |

A* gives the same path and cost 40, but it expanded 5 cells instead of 8. Here is the catch. A* is only guaranteed to find the shortest path if H **never overestimates** the real remaining cost. Such an H is **admissible** (extra word). If h is too big, the best route can wait in the list and A* may return a longer route. If H = 0 everywhere, A* becomes Dijkstra. In games we prefer A*.

In the exam: "Dijkstra versus A*"; "when does A* fail?"
Full detail: Part 9 below.

**Idea 13: Big maps, navigation meshes and smooth paths**

Searching cell by cell on a huge map is slow. **Hierarchical pathfinding** groups cells into big blocks, searches the blocks first, then searches inside each block ("country, then city, then street"). The result can be slightly longer than the best path.

A **navigation mesh (NavMesh)** covers the walkable floor with a few **convex** polygons. Convex means no dents: any two points inside can be joined by a straight line that stays inside. So an agent walks straight inside one polygon with no search. A* only chooses which polygons to cross. The path can zig-zag, so **path smoothing** deletes waypoints you can skip in a straight line. Pipeline: bake (build the mesh), locate, search (A*), smooth, steer.

The NavMesh is the map. A* is the search that runs on it. They are not alternatives. In Unity: **NavMeshAgent** walks, **NavMeshObstacle** is a moving thing to avoid, **OffMeshLink** joins two pieces (a jump).

In the exam: "What is a NavMesh and how does an agent use it?"
Full detail: Part 10, Part 12 and Part 16 below.

**Idea 14: A flow field serves a whole crowd**

Five thousand units walk to one castle. Running A* five thousand times is too slow. Instead, run one **flood fill** (a Dijkstra that starts at the **target** and spreads outward). Each cell stores its distance to the target. Then each cell stores an arrow pointing to the neighbour with the smallest number. The numbers and arrows are the **flow field** (also called a **Dijkstra map**). A unit reads the arrow under its feet and steps that way.

Tiny example from the note (steps cost 1, `#` is a wall, T is the target):

```
distance field            flow field
 7   6   #   2   1         >   v   #   >   v
 6   5   #   1   T         >   v   #   >   T
 5   4   3   2   1         >   >   >   >   ^
```

The top-left cell (7) has neighbours 6 and 6, so either arrow works.

In the exam: "Thousands of units walk to one target: which technique?" Flow field: one fill per target, not one search per unit.
Full detail: Part 13 below.

**Idea 15: Influence maps tell a strategy AI where to act**

Strategy needs to know where to go. Each object **extrudes influence**: it adds a number to the cells near it, smaller with distance. My objects count positive. Enemy objects count negative. The official formulas:

```
My Influence        I₊   (all influence from my objects)
Opponent Influence  I₋   (all influence from enemy objects)
Influence map       I_Δ = I₊ − I₋    who controls the cell
Tension map         T   = I₊ + I₋    how much force from both sides
Vulnerability map       = T − I_Δ    tension I do not control
```

Tiny example (new, checked with Python): six cells in a row. My unit is on cell 2 with strength 3. It loses 1 per cell of distance. The enemy has strength 3 on cell 5.

```
Cell                      1    2    3    4    5    6
I₊ (mine)                 2    3    2    1    0    0
I₋ (opponent)             0    0    1    2    3    2
Influence  I₊ − I₋        2    3    1   −1   −3   −2
Tension    I₊ + I₋        2    3    3    3    3    2
Vulnerability T − I_Δ     0    0    2    4    6    4
```

Decisions from the slide: build defences where my vulnerability is **highest**. Put workers where it is **lowest**. Send soldiers where tension is **highest**. Expand where tension is **lowest** and I have a slight advantage. Hook: **V-low = hide, V-high = defend, T-high = fight, T-low = grow.**

In the exam: "How can an RTS (real-time strategy game) AI be strategic? Give the formulas."
Full detail: Part 14 below.

**Smaller topics you should recognise**

- **State space of tic-tac-toe**: board positions form a graph. Minimax (assume the opponent picks your worst case) and MCTS (Monte Carlo tree search: play many random games) search it *(extra)*.
- **Naive movement**: "I know where the target is, I move there." It fails at a wall.
- **Reinforcement learning**: a network learns by trial, error and reward. Demo only; hard to design and costly.
- **Genetic algorithm and fitness function**: score each candidate, keep the best, copy with small changes. The fitness function says what "good" means (asked in 2023-24).
- **Case study**: a cover shooter uses a sight cone, behaviour tree, utility scores for cover, influence map, NavMesh and A*.
- **Bigger agents on a grid**: a 3 × 3 group needs the whole square free.
- **Labs**: W11 (Unity) uses NavMesh Surface, Bake, NavMeshAgent, NavMesh Link and NavMeshObstacle. W12 (Unreal) builds a slime with a Behavior Tree, Blackboard and decorators.
- **Steering and flocking** *(extra)*: seek, flee, arrive; boids (a flocking model) with separation, alignment and cohesion.

### 4. How to answer the exam questions, step by step

**Recipe A: "Run A* on this grid and show the steps"**

1. Write the rules: straight 10, diagonal 14, h = 10 × (columns + rows to B), f = g + h, tie = most recently added, no corner cutting.
2. Expand the open cell with the lowest f. List each neighbour with g, h, f and parent. If a neighbour already has a worse g, update it.
3. Stop when B is the **current** cell. Follow the parents back and add the costs.

Worked example from the note (A = (1, 2), B = (5, 2), the wall is in column 3, rows 1 and 2):

```
       col   1   2   3   4   5
     row 1   .   .   #   .   .
     row 2   A   .   #   .   B
     row 3   .   .   .   .   .
```

| Step | Expand (lowest f) | New or changed cells: g, h, f |
|---|---|---|
| 1 | A (g 0, f 40) | (2,2): 10, 30, 40. (2,1): 14, 40, 54. (2,3): 14, 40, 54. (1,1): 10, 50, 60. (1,3): 10, 50, 60 |
| 2 | (2,2) (f 40) | Nothing changes: the wall blocks, and the corner cut to (3,3) is not allowed |
| 3 | (2,3) (f 54, tie, newest) | (3,3): 24, 30, 54 |
| 4 | (3,3) (f 54, newest) | (4,3): 34, 20, 54. The diagonal to (4,2) cuts a corner: not allowed |
| 5 | (4,3) (f 54) | B: 48, 0, 48. (4,2): 44, 10, 54. (5,3): 44, 10, 54 |
| 6 | B (f 48) | Target: stop |

Path A → (2,3) → (3,3) → (4,3) → B. Cost 14 + 10 + 10 + 14 = 48. A* expanded 6 cells. Dijkstra expands 11.

**Recipe B: "Show Dijkstra on this graph"**

Follow Idea 11. Note example: S–A = 4, S–B = 1, B–A = 2, A–T = 1, B–T = 5. Current S: A = 4, B = 1. Current B (1): A = 3 (update), T = 6. Current A (3): T = 4 (update). Current T (4): stop. Path S → B → A → T, cost 4.

**Recipe C: "Compare / explain" questions**

Frame: "X is ___ . Y is ___ . The main difference is ___ . Use X when ___ . Use Y when ___ ."

FSM versus behaviour tree: "An FSM is a graph where a node is a state and an edge is a condition. A behaviour tree is a tree of tasks with sequence and selector nodes. The main difference is how you add behaviour. An FSM needs a new state and arrows to many states. A behaviour tree needs one new branch, and sub-trees can be reused. I use an FSM for a few clear modes, such as a ghost, and a behaviour tree for many layered behaviours."

Dijkstra versus A*: "Both expand the cheapest known node. Dijkstra uses D, the cost from the start. A* uses F = D + H, where H guesses the cost to the target. Dijkstra is slower but always shortest. A* is faster but only shortest if H never overestimates."

**Recipe D: "Design a guard" or "Can the enemy see the player?"**

For a design, name Sense (sight cone, hearing), Think (FSM for a few modes, behaviour tree for many) and Act (NavMesh with A*). Mark the initial state and write a condition on every arrow. For sight, follow Idea 3 and compare f · d̂ with cos(half the field of view). Example: f · d̂ = 0.6 and FOV 120° gives cos 60° = 0.5, so the target is inside the cone. It is seen only if the ray cast reaches it.

**Recipe E: strategy and crowds**

For influence maps, write the three formulas and one example: I₊ = 5, I₋ = 3 gives I_Δ = 2, T = 8, vulnerability = 8 − 2 = 6. For a crowd, answer "flow field": one fill from the target is shared by all units.

### 5. Quick check

1. What are the three reasons not to use a very strong AI in a game?
Answer: It is not fun (always wins), not designable, and costly.

2. A sequence has children P, Q, R. P succeeds, Q fails. What does the sequence return, and is R run?
Answer: The sequence fails at Q. R is never run.

3. A selector has children P, Q, R. P fails, Q succeeds. What does it return, and is R run?
Answer: It succeeds at Q. R is never run.

4. A cell is 5 columns and 2 rows from the target. Give the Manhattan h with cell size 10.
Answer: 10 × (5 + 2) = 70.

5. Three tasks have utility scores 2, 3 and 5. If the score is a probability, what is the chance of the third task?
Answer: 5 / (2 + 3 + 5) = 5/10 = 0.5.

6. In a cell, I₊ = 6 and I₋ = 2. Give influence, tension and vulnerability.
Answer: Influence = 6 − 2 = 4. Tension = 6 + 2 = 8. Vulnerability = 8 − 4 = 4.

7. When is A* guaranteed to return the shortest path?
Answer: When H never overestimates the real remaining cost.

8. Why must every NavMesh polygon be convex?
Answer: Any two points inside one convex polygon are joined by a straight line that stays inside, so the agent walks straight with no search.

### 6. Where to go next

1. Read the Parts marked ★★ first: 3.2 (FSM), 5.1, 5.2 (behaviour trees), 8.1 and 8.2 (Dijkstra), 9.2, 9.4, 9.6 (A*), 12.1 and 12.3 (NavMesh and smoothing), 13.2 (flow field), 14.3 and 14.4 (influence maps).
2. Then read the other ★ sections of Parts 1, 2, 4, 6, 11 and 16.
3. Do Group I (Game AI) in `5 - Calculation Drills.md`.
4. Do the section "Lecture 9 — Game AI" in `6 - MC Question Bank.md`.
5. Do the AI questions in `3 - Mock Exam A.md` and `4 - Mock Exam B.md`.
6. Practise the worked questions in "How this gets examined": Question 1 (A*), 2 (FSM versus tree), 4 (sight cone), 6 (Dijkstra versus A*), 9 (influence maps, flow field) and 10 (fitness function, asked in 2023-24).
7. Finish with "Common mistakes" and "Check yourself" at the end of this note.

---

## The lecture in one minute

- Game AI is **not** about building a model that always wins. Slide 4: the key point is "to develop solutions that can **display intelligent-like behavior that can support gameplay**", and the AI must be **designable**.
- Every agent runs a **Sense → Think → Act** loop (slide 10). Sensing is modelled with a **sight cone** and a simplified **hearing** model.
- **Decision making ("when to do what")** goes up a ladder of tools: rule-based AI (if-else) → finite state machine (FSM) → hierarchical FSM → decision tree → behaviour tree → utility system → GOAP (planning).
- **Pathfinding ("how to go where")**: break the map into cells, treat it as a graph, and search it. Depth-first search works by luck. **Dijkstra** radiates outward and always finds the shortest path. **A\*** adds a heuristic H and is faster.
- A* picks the node with the lowest **F = G + H**, where G is the cost so far and H is the estimated cost to the target. It is only guaranteed shortest "if the heuristic cost is always lower than the actual cost" (slide 76).
- Big maps: **hierarchical pathfinding** (search coarse blocks first). Free-form maps: **navigation mesh** (convex walkable polygons) plus **path smoothing**.
- Crowds: **flow field** (flood fill outward from the target, every agent just follows the arrows).
- Strategy: **influence map**, **tension map**, **vulnerability map** tell an RTS AI where to attack, defend and expand.
- **GOAP** turns "what should I do" into a pathfinding problem over world states and solves it with A*.
- **Reinforcement learning** trains a network to drive a car or finish a level. It is shown as a demo only; it is hard to design with and costly.

| Question the exam asks | Tool from this lecture |
|---|---|
| "Why not use AlphaGo / an LLM for the enemies?" | Slides 4 and 8: fun, designability, cost |
| "Design the AI of a guard that patrols, chases, attacks" | FSM (slide 15) or behaviour tree (slides 23–28) |
| "Compare FSM and behaviour tree" | Slides 17, 20, 23 |
| "How does the NPC pick what to do in The Sims?" | Utility system (slides 30–31) |
| "How does the enemy know it can see the player?" | Sight cone (slide 11) + dot product + ray cast |
| "Find the shortest path on this grid, show the steps" | Dijkstra (slide 38) or A* (slide 59), costs 10 and 14 |
| "Dijkstra vs A*; when does A* fail to be shortest?" | Slide 76, admissible heuristic |
| "What is a NavMesh and how does an agent use it?" | Slides 84–92, Lab W11 |
| "Thousands of units walk to one target, how?" | Flow field (slides 96–98) |
| "How can an RTS AI be strategic?" | Influence, tension and vulnerability maps (slides 100–102) |
| "The NPC should plan its own action sequence" | GOAP (slides 81–82) |

Memory hook for the decision-making ladder: **R**ules, **F**SM, **H**FSM, **D**ecision tree, **B**ehaviour tree, **U**tility, **G**OAP → "**R**eal **F**ighters **H**ave **D**ecent **B**rains, **U**sually **G**ood".

---

## Words you need

| Term | Slide wording | In plain words |
|---|---|---|
| Game AI | "solutions that can display intelligent-like behavior that can support gameplay" (4) | Code that makes characters look smart enough to be fun to play against |
| Designable | "the AI needs to be designable" (4) | A designer can tune and predict what it does |
| State space search | "the process of finding a solution path from the start state to a goal" (6) | Treat a problem as a graph and search it |
| Sense-Think-Act | Slide 10 | The loop every agent runs: read the world, choose, do |
| Sight cone | "you can use sight cone to model" sensing (11) | A wedge in front of the eyes; inside it and not blocked = seen |
| Rule-based AI | "Fancy name for if-else statements" (13) | A list of if-then rules checked top to bottom |
| FSM | "A node is a state and an edge is a condition" (15) | The agent is in exactly one state; conditions move it to another |
| Hierarchical FSM | "organize the FSM into a hierarchy" (18) | A state that contains its own small FSM |
| Decision tree | "Each decision node is considering an attribute. Each leaf node is the action or state" (21) | A flowchart of questions that ends in an action |
| Behaviour tree | "A tree-like structure for describing the order of task execution" (23) | A tree of tasks run from the root, left to right |
| Sequence node (→) | "where you execute the nodes one by one" (26) | AND: do the children in order, stop at the first failure |
| Selector / fallback node (?) | "where you select the first successful node" (26) | OR: try children in order, stop at the first success |
| Utility | "Utility is measured by a score" (30) | A number saying how much the NPC wants a task right now |
| Pathfinding | "figuring out the path" from A to B (33) | Finding a route around obstacles |
| Dijkstra's algorithm | Slide 38 | Always expand the unvisited node with the smallest distance D from the start |
| Heuristic H | "look if you are at least getting closer to the target" (58) | A quick guess of the remaining cost to the target |
| A* | "F(b) = D(c) + e + H(b)" (59) | Dijkstra plus a heuristic that pulls the search toward the target |
| g, h, f | "g = D(n) + e, and h = H(n)" (61) | g = cost from start, h = guess to target, f = g + h |
| Manhattan distance | Slide 60: "30 + 20 = 50" | Horizontal steps + vertical steps, no diagonals |
| Euclidean distance | Slide 60 | Straight-line distance √(dx² + dy²) |
| Hierarchical pathfinding | "convert cells into grids" (77) | Group cells into big blocks and search the blocks first |
| GOAP | "we convert the logic of the AI as a path finding problem" (81) | The AI plans its own action sequence with A* |
| Goal / Action / Plan | Slide 81 | Desired world state / step with preconditions and effects / sequence of actions |
| Navigation mesh | "just a representation of walkable areas" (86) | Walkable floor cut into convex polygons |
| Convex | "all points in the convex shape can be connected via a straight line without going out of the shape" (85) | No dents |
| Path smoothing | "gradually remove redundant points" (88) | Delete waypoints you can skip in a straight line |
| NavMeshAgent | Label on slide 92 | The Unity component that makes a character walk on the NavMesh |
| NavMeshObstacle | Label on slide 92 | A moving thing agents must walk around |
| OffMeshLink | Label on slide 92 | A shortcut joining two NavMesh pieces (jump, ladder, drop) |
| Flow field | "The distances/directions of the field are called a flow field (or Dijkstras Maps)" (96) | Every cell stores which way to step to get closer to the target |
| Influence map | "My Influence − Opponent Influence" (101) | A grid showing who controls each area |
| Tension map | "My Influence + Opponent Influence" (101) | Where a lot of force from both sides meets |
| Vulnerability map | "Tension map − Influence map" (101) | Where there is tension but I am not in control |
| Reinforcement learning | "Training a network to use a race car" (105) | Learning by trial, error and reward |

---

## Part 1 — What game AI is for (slides 1–8)

> **In plain words.** This part says what game AI is for. A game wants characters that look smart and make the game fun. It does not want an enemy that always wins. The exam asks "why not use a very strong AI?" and the answer is fun, designable, cost.
>
> **Words in this part.** *AI* = artificial intelligence, code that makes a machine act smart. *Game AI* = code that makes characters look smart and support play. *Designable* = a designer can tune and predict it. *AlphaGo* = a strong AI that beats humans at Go. *LLM* = large language model, a chatbot-style AI. *Graph* = dots (nodes) joined by lines (edges). *Node* = one dot in a graph. *Arc* = a line joining two nodes. *Root* = the start node at the top. *State* = one situation, such as a board position. *State space search* = looking through a graph of states for a solution path. *Minimax* = pick the move that is best if the opponent plays its best. *MCTS* = Monte Carlo tree search, which plays many random games to rate moves.

Section title on slide 2: "Preliminary Discussion — Regarding Game AI".

### 1.1 Academic AI vs game AI ★ (slides 3–4)

Slide 3 starts with what everyone knows: "Machine learning with deep models can beat humans" and "AlphaGo can beat human in Chinese boardgame Go" (picture of a Go board).

Slide 4 then asks: "So, is it a good idea to use models that always beat human players?" and answers "Of course, the answer is **NO**."

The four statements on slide 4 are worth knowing almost word for word:

1. "AI for games is not about developing a model that always win."
2. "The key point for AI in games is to develop solutions that can **display intelligent-like behavior that can support gameplay**."
3. "In fact, the AI needs to be **designable**."
4. Being designable "may leave many machine learning models unsuitable".

In plain words:

| | Academic AI | Game AI |
|---|---|---|
| Goal | Best possible answer, win, be optimal | Make the game fun; look smart, lose gracefully |
| Judged by | Accuracy, win rate | Player experience |
| Control | The model decides; hard to explain | The designer must be able to tune and predict it |
| Cost | Can use huge compute | Must run every frame for many agents, cheaply |

"Designable" means a designer can say "this guard should notice the player after two seconds and give up after ten" and get exactly that. A trained neural network cannot easily be told that.

### 1.2 Where AI is used in games (slide 5)

Slide 5 lists the kinds of problems:

- "How to determine the best route to go to find enemies, food or treasures?" (pathfinding)
- "How and what to buy of needed weapons with minimal amount of money, and maximum number of rewards?" (optimisation)
- "How to win a board, chess or any computer game?" (game-tree search)
- "How to organize our resources to protect our game assets?" (strategy)
- "How to interact with the player?" (behaviour, dialogue)

### 1.3 AI as a graph: state space search ★ (slides 6–7)

Slide 6: "Although not true in all cases, loosely, we can frame AI for games with a **graph**."

- "**Nodes** of a graph correspond to partial problem solution **states** and the **arcs** correspond to **steps** in a problem-solving process."
- "One or more **initial states** ... form the **root** of the graph."
- "The graph also defines one or more **goal conditions**, which are solutions to a problem instance."
- "**State space search** characterises problem solving as the process of finding a solution path from the start state to a goal."

This one idea returns three times in the lecture:

| Problem | Node | Edge | Goal |
|---|---|---|---|
| Board game (slide 7) | A board position | A legal move | A winning position |
| Pathfinding (slide 35) | A cell or place on the map | A step to a neighbour | The target cell B |
| GOAP (slide 82) | A world state | An action | The desired world state |

Slide 7 shows part of the state space of tic-tac-toe: the empty board at the top, the possible first moves under it, the replies under those, and so on.

```
                [ empty board ]                 <- initial state (root)
              /        |        \
        [X corner] [X centre] [X edge] ...      <- states after one move
          / | \      / | \      / | \
        ...O replies...                         <- states after two moves
```

For a small game the whole graph can be searched, so "The AI will always draw or win…". Slide 7 then asks "How can we make the AI more fun?" The answer of the lecture is: do not aim for perfect play; aim for behaviour that supports the game.

(extra, beyond the slides) The classic way to search such a tree is **minimax**: assume I pick the move that is best for me and the opponent picks the move that is worst for me, and score positions from the leaves up. **Monte Carlo tree search (MCTS)** does the same job for huge games such as Go by playing many random games from each candidate move and preferring the moves that win most often; AlphaGo combines MCTS with neural networks. Neither is named on the slides. Know the names for an MCQ; no working is needed.

### 1.4 Cost of AI (slide 8)

"In addition, it is not just the issue of fun. Using powerful AI, like LLM, also does not make sense in terms of **cost**."

The slide shows the indie game *Teach My Little Sister How to Drive*, where the player talks to an AI-controlled sister. Its free demo sent every player's voice and text to cloud LLMs, and when a streamer made it popular it cost the developer "over \$1,000 per day" in AI token and API fees.

So there are three reasons not to drop a powerful model into a game. Memory hook **F-D-C**: not **F**un (always wins), not **D**esignable, **C**ostly.

---

## Part 2 — Decision making: Sense, Think, Act (slides 9–12)

> **In plain words.** Every character repeats three steps: sense the world, think about what to do, act. This part also shows how a game models seeing (a wedge-shaped sight cone) and hearing (distance through doors). The exam asks you to decide whether a guard sees the player with a dot product.
>
> **Words in this part.** *Sense-Think-Act* = the loop of reading the world, choosing, then doing. *Agent* = a character controlled by the computer. *Frame* = one picture update of the game. *Sight cone* = a wedge in front of the eyes where the guard can see. *FOV* = field of view, the full angle of the wedge. *Vector* = an arrow with a direction and a length. *Unit vector* = an arrow of length 1. *Dot product* = a number that says how much two arrows point the same way. *cos* = cosine, a calculator button that turns an angle into a number. *Ray cast* = an invisible line that reports the first thing it hits. *Line of sight* = no wall between the eye and the target. *d̂* = say "d hat", the arrow d shrunk to length 1. *f* = the guard's forward arrow. *R* = the view distance. *Diffraction* = sound bending around objects in real life.

Section title on slide 9: "Decision Making — **When to do what**". (The second half of the lecture, pathfinding, is "How to go where".)

### 2.1 The Sense-Think-Act loop ★ (slide 10)

| Step | Slide wording | Slide example |
|---|---|---|
| **Sense** | "Perceiving the world. Reading the game state." | "Checking whether the enemy (player) is near or not" |
| **Think** | "Considering the options based on current state. Highly related to Sense." | "Enemy detected, considering whether to (1) move to enemy or (2) perform attack at distance" |
| **Act** | "Choose a new game state." | "move to enemy" |

```
        +---------+      +---------+      +---------+
  world |  SENSE  | ---> |  THINK  | ---> |   ACT   | world changes
  ----> | see,hear|      | decide  |      | move,hit| ------+
        +---------+      +---------+      +---------+       |
             ^                                              |
             +----------------------------------------------+
                          repeats every frame / tick
```

The picture on the slide is a monster with the name plate "Lv50 Territorial Cactuar": a territorial enemy that reacts only when the player comes near, which is the Sense step.

Everything in Parts 3 to 6 and Part 11 (rules, FSM, trees, utility, GOAP) is a way to do **Think**. Pathfinding (Parts 7 to 13) serves **Act**.

### 2.2 Sensing with a sight cone ★ (slide 11)

> **How to read this.** The note tests three things in order. First range: find d = P − G, the arrow from guard to target, and check its length |d| against the view distance R. Second angle: shrink d to length 1 to get d̂, work out f · d̂, and compare it with cos(FOV / 2). If f · d̂ is at least that number, the target is inside the cone. Third line of sight: cast a ray, and the target is seen only if the ray hits it first. Do the cheap tests first and the ray cast last.

"For sensing, you can use **sight cone** to model. Of course, you can mix with other variables (brightness of the scene). Zelda BOTW has a similar system."

The slide has three pictures:

1. A side view of a human head with the real limits of vision: normal line of sight about 10° below horizontal when standing (15° when seated), colour discrimination up to 25° above and 30° below, and the visual limit of the eye 50° above and 70° below. The point: real eyes only see a wedge, so game eyes can too.
2. A top-down game view: a guard with a grey fan-shaped cone drawn as many rays. Red balls inside the cone are seen. Blue balls outside the cone, or behind the orange boxes, are not. The rays stop at the boxes, which shows that walls block sight.
3. A small diagram: a blue "character" circle with a yellow wedge labelled "field of view (collision detector)". Two orange dots inside the wedge are "spotted"; a green dot outside is "not spotted".

```
Top view (x to the right, z forward = up the page)

          \                       /
           \   * P2    * P1      /           P1: in range, inside the cone, clear line   -> seen
            \  #####            /     * P3   P2: inside the cone, but the ray from G
             \                 /                 hits the wall ##### first               -> not seen
              \               /              P3: outside the angle                       -> not seen
               \      ^      /
                \     |     /                The two slanted lines are FOV/2 on each
                 \    |    /                 side of the forward arrow.
                  \   |   /
                   \  |  /
                    \ | /
                     (G)                     G = guard, arrow = forward direction f
```

The slide stops at the picture. The usual way to compute it uses the dot product from the vector maths lecture (extra, beyond the slides, but this is the standard exam-style calculation). A target is **seen** when all three tests pass:

```
Given: eye position G, unit forward vector f, view distance R, field of view FOV (full angle),
       target position P

1. Range test      d = P − G            |d| ≤ R ?
2. Angle test      d̂ = d / |d|          f · d̂ ≥ cos(FOV / 2) ?
3. Line of sight   cast a ray from G along d̂ with length |d|.
                   The first thing it hits must be the target (no wall in between).
```

Why the dot product works: for unit vectors, f · d̂ = cos θ, where θ is the angle between the forward direction and the direction to the target. Cosine gets smaller as the angle grows, so "angle ≤ half-angle" is the same as "cos θ ≥ cos(half-angle)". No inverse cosine is needed.

**Worked example.** Guard at G = (2, 0, 3), facing f = (0, 0, 1). FOV = 90° (so the half-angle is 45°), view distance R = 10. Player at P = (5, 0, 7).

```
d    = P − G = (5−2, 0−0, 7−3) = (3, 0, 4)
|d|  = √(3² + 0² + 4²) = √25 = 5          5 ≤ 10          range test passes
d̂    = (3/5, 0, 4/5) = (0.6, 0, 0.8)
f·d̂  = 0·0.6 + 0·0 + 1·0.8 = 0.8
cos(45°) = 0.7071                          0.8 ≥ 0.7071    angle test passes
(the angle itself is cos⁻¹(0.8) = 36.87°, which is less than 45°)
Ray from G toward P, length 5: if the first hit is the player, the player is SEEN.
```

A second player at Q = (8, 0, 5): d = (6, 0, 2), |d| = √40 = 6.3246, d̂ = (0.9487, 0, 0.3162), f · d̂ = 0.3162 < 0.7071. The angle is 71.57°, outside the cone. **Not seen**, and no ray cast is needed.

```
function CanSee(guard, target):
    d = target.position - guard.eyePosition
    if length(d) > viewDistance:                      return false   // too far
    dir = d / length(d)
    if dot(guard.forward, dir) < cos(fov / 2):        return false   // outside the cone
    hit = Raycast(guard.eyePosition, dir, length(d))
    return hit.object == target                                      // nothing in the way
```

In Unity: `Vector3.Dot(transform.forward, dir) >= Mathf.Cos(halfAngle * Mathf.Deg2Rad)` and `Physics.Raycast(eye, dir, out hit, viewDistance)`. Do the cheap tests first and the ray cast last, because the ray cast is the expensive one.

"Mix with other variables (brightness of the scene)" means the cone can shrink or the detection can slow down when the target stands in the dark or crouches. Stealth games such as *Zelda: Breath of the Wild* (named on the slide) do this.

### 2.3 Sensing with hearing (slide 12)

"On the left, it is an illustration of how sound travels in reality. On the right, it shows a possible, simplified sound model."

- Left picture: real sound spreads as waves, bends around a post ("diffraction around post") and spreads again after a gap in a wall ("diffraction past small opening"). Simulating this is far too expensive.
- Right picture: a floor plan with a "Source" (music note) in the bedroom and a "listener" in the living room. The sound is modelled as a path that goes **through the doorways**, and the listener hears it as if it came from a "Virtual position" at the door.

In plain words: a game does not simulate waves. It measures the walking distance from the sound to the listener through doors (a pathfinding distance, not a straight line through walls) and says "heard" if that distance is short enough. The simplest version (extra) is just a radius: `if distance(noise, guard) < hearingRadius then heard`.

---

## Part 3 — Rule-based AI and finite state machines (slides 13–20)

> **In plain words.** This part starts with the simplest brains. A rule list checks if-else lines in order. A finite state machine (FSM) keeps one current state and moves along arrows when a condition is true. The exam asks you to draw an FSM and to say why big FSMs become messy.
>
> **Words in this part.** *Rule-based AI* = a list of if-then rules checked from the top. *Priority* = which rule wins when several are true. *FSM* = finite state machine, a set of states with condition arrows. *State* = what the agent is doing now. *Edge* = an arrow between two states. *Condition* = a yes-or-no test on an arrow. *Initial state* = the state the agent starts in. *Tick* = one update step of the AI. *Self-loop* = an arrow that returns to the same state. *State explosion* = the number of states grows very fast. *Hierarchical FSM* = an FSM with small FSMs inside big states. *Super-state* = a big state that holds a small FSM. *Attribute* = one current fact, such as low health. *Playmaker* = a Unity tool to draw FSMs. *HP* = hit points, the health number. *Mana* = the points used for spells.

### 3.1 Rule-based AI ★ (slides 13–14)

Slide 13: "**Fancy name for if-else statements**."

```
If X, then Y
If Event/Situation/Properties, then Action
```

Slide 14: "**The order of the statements indicates priorities**." The game developer designs this order. The slide shows the same four rules in two orders:

```
Order 1                                      Order 2 (re-ordered)
If See Enemy, then Chase                     If Low HP, then Retreat
If Low HP and High Mana, then Self-heal      If Low HP and High Mana, then Self-heal
If Low HP, then Retreat                      If See Enemy, then Chase
Else Wander                                  Else Wander
```

The first rule that is true wins. Walk through one situation: the NPC sees an enemy, has low HP and high mana.

- Order 1: rule 1 is true, so it **chases** (a brave, reckless NPC).
- Order 2: rule 1 is true, so it **retreats** (a careful NPC). Notice that in Order 2 the self-heal rule can never fire, because whenever "Low HP and High Mana" is true, "Low HP" is already true one line above. Putting a general rule above a more specific one hides the specific one.

Slide verdict: "**Not able to support complex design**."

| Strengths | Weaknesses |
|---|---|
| Trivial to write and read | Priorities are hidden in the order of the lines |
| Fast | No memory of what it was doing; every tick starts from the top |
| Fine for very simple enemies | Grows into a tangle as rules are added |

Used by (extra): simple enemies such as the Terraria zombie on slide 34 ("the player is on the left, I move to the left").

### 3.2 Finite state machine (FSM) ★★ (slides 15–16)

> **How to read this.** Read the diagram as boxes and arrows. Each box is a state; each arrow has a condition such as `see true`. Start in the initial state (Roam). Each tick, check the conditions on the arrows that leave the current state, in the order of the flowchart (`blue` first, then `seePlayer`). If one is true, follow that arrow. The walk-through table shows the input, the old state, the arrow taken and the new state.

Slide 15: "Instead, we can use a finite state machine (FSM). **A node is a state and an edge is a condition**."

The idea: the agent is always in exactly **one** state (what it is doing now). Each state has outgoing edges. Each edge has a condition. When a condition becomes true, the agent moves along that edge to a new state.

The slide's example is a Pac-Man ghost with three states and two inputs: `see` (the ghost sees Pac-Man) and `blue` (Pac-Man ate a power pellet, so the ghost is blue and can be eaten).

```
                              see false
                               +----+
                               |    v
             +------------------------------------+
             |                ROAM                |
             |          (initial state)           |
             +------------------------------------+
               |  ^                          ^  |
      see true |  | see false     blue false |  | "see false" on the slide
               v  |                          |  v (read it as: blue true)
     +---------------+                    +---------------+
     |               | <--- see true ---- |               |
     |     CHASE     |                    |     EVADE     |
     |               | ---- blue true --> |               |
     +---------------+                    +---------------+
        ^       |                            ^       |
        +-------+ see true                   +-------+ blue true
```

| From | Condition on the edge | To |
|---|---|---|
| Roam | see false | Roam (stay) |
| Roam | see true | Chase |
| Chase | see true | Chase (stay) |
| Chase | see false | Roam |
| Chase | blue true | Evade |
| Evade | blue true | Evade (stay) |
| Evade | see true (and no longer blue) | Chase |
| Evade | blue false | Roam |

The slide also draws an arrow from Roam to Evade and labels it "see false". By the logic of slide 16 a roaming ghost should start evading when it turns blue, so in an answer label that edge "blue true".

Slide 16 redraws the same machine as two flowcharts, one per starting state, which makes the priority clear. From Chase (and the same from Evade):

```
   [state] --> < blue = true? > -- Yes --> (Evade)
                      |
                      No
                      v
               < seePlayer? > -- Yes --> (Chase)
                      |
                      No
                      v
                   (Roam)
```

So `blue` is checked first, then `seePlayer`.

**Walk-through.** Start in Roam.

| Tick | Input | State before | Edge taken | State after |
|---|---|---|---|---|
| 1 | see = false, blue = false | Roam | see false (self-loop) | Roam |
| 2 | see = true, blue = false | Roam | see true | Chase |
| 3 | see = true, blue = false | Chase | see true (self-loop) | Chase |
| 4 | Pac-Man eats a pellet: blue = true | Chase | blue true | Evade |
| 5 | blue = true | Evade | blue true (self-loop) | Evade |
| 6 | pellet wears off: blue = false, see = true | Evade | see true | Chase |
| 7 | see = false | Chase | see false | Roam |

**Pseudo-code.**

```
enum State { Roam, Chase, Evade }
state = Roam                                   // initial state

function Update():
    switch state:
        case Roam:
            Wander()
            if blue:            state = Evade
            else if seePlayer:  state = Chase
        case Chase:
            MoveTowards(player)
            if blue:               state = Evade
            else if not seePlayer: state = Roam
        case Evade:
            MoveAwayFrom(player)
            if not blue:
                if seePlayer:  state = Chase
                else:          state = Roam
```

| Strengths | Weaknesses |
|---|---|
| Easy to draw, explain and debug: you always know the current state | The number of edges explodes as states are added (slide 17) |
| Remembers what it is doing (unlike a bare rule list) | Adding one new feature can multiply the states |
| Cheap: one switch per tick | Hard to reuse a piece of one FSM in another |
| Predictable, so designers like it | Can only be in one state at a time |

Games (slides): Pac-Man ghosts (15); the Unity asset **Playmaker** (19). (extra) Most classic enemies, and Unity's Animator Controller is also a state machine.

### 3.3 The state explosion (slide 17)

Slide 17 shows a larger FSM for a shooter bot. Four events drive it:

```
E = Enemy Seen     S = Sound Heard     D = Die     L = Low Health
```

The states are named by which events are true: Spawn (D), Wander (−E, −D, −S, −L), Wander-L (low health), Attack-E, Attack-ES, Chase (sound heard, no enemy seen), Retreat-E, Retreat-S, Retreat-ES. A minus sign means "not". Arrows labelled E, −E, S, −S, L, −L, D cross between almost every pair of states.

The caption is the lesson: "**Each feature with N values can require N times as many states**." Adding the yes/no feature "Low Health" turned Wander into Wander and Wander-L, Attack into Attack and Retreat, and so on: about twice the states and many more edges.

### 3.4 Hierarchical FSM ★ (slide 18)

"You can also organize the FSM into a **hierarchy**. Particularly useful for specifying **higher level states** (e.g. strategy for an agent)."

The slide draws one big state "Wander" that contains its own small FSM, with three other states outside it:

```
  +------------- WANDER (one state that contains its own FSM) -------------+
  |                                                                        |
  |   (Start) ----> (Pick-up Powerup) <----> (Turn Right)                  |
  |      |                  ^                     ^                        |
  |      |                  v                     v                        |
  |      +----------> (Go-through Door) <---------+                        |
  |                                                                        |
  +------------------------------------------------------------------------+
        ^  |  E / -E             ^  |  S / -S             ^  |  Die
        |  v                     |  v                     |  v
     +--------+               +--------+               +--------+
     | Attack |               | Chase  |               | Spawn  |
     +--------+               +--------+               +--------+
```

- Top level: Wander ↔ Attack on E / −E (enemy seen / lost), Wander ↔ Chase on S / −S (sound heard / gone), Wander ↔ Spawn on Die.
- Inside Wander: Start leads to each of the other three (Pick-up Powerup, Turn Right, Go-through Door), and those three are connected to each other in both directions.

Why it helps: the edge "E → Attack" is drawn **once**, from the whole Wander super-state. Without the hierarchy, each of the four inner states would need its own edge to Attack, to Chase and to Spawn (12 edges instead of 3).

(extra) Used for layered behaviour, for example a top level "Combat / Patrol / Flee" where Combat contains "Take cover / Shoot / Reload".

### 3.5 Playmaker (slide 19) and the problem with FSM ★ (slide 20)

Slide 19: "There is FSM asset for Unity": **Playmaker**, a visual FSM editor (the screenshot shows boxes such as DoAttack, DoCriticalAttack joined by arrows over a game called "Dueling Blades").

Slide 20, "Problem with FSM", reuses the cluttered diagram of slide 17:

- "The FSM we have now is quite **cluttered**."
- "If each of the node is highly related to each other such that they almost always connect, it is increasingly similar to a **rule-based system** we have before."
- "Essentially, we are considering the current features of the situation (or **attributes**) to select a state."

In plain words: when every state connects to every other state, the current state no longer matters. The next state depends only on the attributes (E, S, D, L). Then it is simpler to look at the attributes directly, which is what a decision tree does.

---

## Part 4 — Decision trees (slides 21–22)

> **In plain words.** A decision tree is a flowchart of questions that ends in an action. You start at the top and follow the answers down. It has no memory, so it is read again from the top each time. The exam asks you to draw one and not to confuse it with a behaviour tree.
>
> **Words in this part.** *Decision tree* = a flowchart of questions that ends in an action. *Decision node* = a box that asks one question. *Leaf node* = an end box that holds the action. *Root node* = the first question at the top. *Attribute* = one current fact the question asks about. *Branch* = a line from a question to an answer. *t / f* = true and false. *E, S, D, L* = enemy seen, sound heard, die, low health. *Sub-tree* = a smaller tree inside a bigger tree.

### 4.1 The idea ★ (slide 21)

- "Instead of going between states, we **directly go to a state based on the attributes**."
- "Each **decision node** is considering an attribute."
- "Each **leaf node** is the action or state."

A decision tree is a flowchart of questions. Start at the **root node**, answer the question, follow the branch, and repeat until you reach a leaf. The leaf is the answer. The tree has no memory: it is read from the root again every time.

The slide's everyday example is "Should I accept a new job offer?":

```
                  [ salary at least $50,000? ]        <- root node (a decision node)
                     yes /              \ no
        [ commute more than 1 hour? ]   ( decline offer )   <- leaf node
             no /           \ yes
   [ offers free coffee? ]   ( decline offer )
       yes /       \ no
 ( accept offer )  ( decline offer )
```

### 4.2 The game example ★ (slide 22)

Slide 22 turns the cluttered FSM of slide 17 into a tree, with the same four events (E = Enemy Seen, S = Sound Heard, D = Die, L = Low Health) and "t = True, f = False":

```
                     [D?]
                  t /    \ f
             (Spawn)      [E?]
                       t /    \ f
                    [L?]        [S?]
                  t /  \ f    t /  \ f
           (Retreat) (Attack) [L?]  (Wander)
                            t /  \ f
                     (Retreat)  (Chase)
```

Reading it as a table:

| D (dead) | E (enemy seen) | S (sound heard) | L (low health) | Leaf |
|---|---|---|---|---|
| t | – | – | – | Spawn |
| f | t | – | t | Retreat |
| f | t | – | f | Attack |
| f | f | t | t | Retreat |
| f | f | t | f | Chase |
| f | f | f | – | Wander |

**Walk-through.** The bot is alive, sees no enemy, hears a sound and has full health: D? f → E? f → S? t → L? f → **Chase** (go and check the sound). One second later it sees the enemy: D? f → E? t → L? f → **Attack**.

```
function Decide():
    if D:        return Spawn
    if E:
        if L:    return Retreat
        else:    return Attack
    else if S:
        if L:    return Retreat
        else:    return Chase
    else:        return Wander
```

The whole nine-state FSM of slide 17 with its dozens of arrows became five questions and six leaves.

| Strengths | Weaknesses |
|---|---|
| Very easy to read and to write | No memory: it cannot say "finish reloading first" |
| Fast: one path from root to leaf | The same sub-tree may be repeated (L? appears twice) |
| No transition arrows to maintain | The leaf is a single action, not a multi-step task |
| (extra) can be learned from data | The order of the questions fixes the priorities |

Games (extra): the creature in *Black & White* learned decision trees from the player's feedback. Decision trees are also the standard picture of "classification" in machine learning.

**Decision tree vs behaviour tree (do not mix them up).** A decision tree asks questions and its leaves are answers. A behaviour tree (next part) runs tasks, and its inner nodes control the *order* in which tasks run.

---

## Part 5 — Behaviour trees (slides 23–28)

> **In plain words.** A behaviour tree is a tree of tasks that the computer runs from the root, left to right. Each task says success or failure. Sequence nodes need all children to pass. Selector nodes need one child to pass. The exam asks you to trace a tree and compare it with an FSM.
>
> **Words in this part.** *Behaviour tree* = a tree that sets the order in which tasks run. *Tick* = run the tree once from the root. *Success / failure* = the answer each node gives its parent. *Rule* = a node that checks a fact and changes nothing. *Action* = a node that does something. *Sequence (→)* = run children in order; fail at the first failure. *Selector (?)* = try children in order; succeed at the first success. *Fallback* = another name for a selector. *Control flow node* = a sequence or selector node. *Task* = any node or sub-tree, treated as one job. *Modular* = built from parts you can reuse. *Abstraction* = hiding detail behind one name. *Decorator* = a gate that lets a branch run only if a fact is true. *Blackboard* = the tree's memory, a table of facts. *Running* = a third answer for a task that is not finished. *Unreal* = a game engine with a built-in behaviour tree editor. *Root (Ø)* = where the tree starts.

### 5.1 What a behaviour tree is ★★ (slide 23)

Slide 23, five bullets:

- "A tree-like structure for describing the **order of task execution**"
- "It help us **modularize** the tasks"
- "Provide an **abstraction** to complex tasks"
- "Somewhat similar to **hierarchical FSM**"
- "**Help human to design the AI!**"

The tree is run ("ticked") from the root. Each node, when run, reports **success** or **failure** to its parent. (extra) Real engines add a third answer, **running**, for a task that takes time such as walking; the parent then waits.

### 5.2 The node types ★★ (slides 25–26)

> **How to read this.** Read every tree from the root downward and from left to right. A rule or action returns success or failure. A sequence (→) runs its children one by one and fails at the first failure. A selector (?) runs its children one by one and succeeds at the first success. Left means higher priority. A decorator is a gate on a branch.

Slide 25: "There are **Rule** and **Action**."

| Node | Drawn as (slide 24) | What it does |
|---|---|---|
| Root | box with Ø | Where execution starts |
| **Rule** (condition) | yellow ellipse | Checks a fact ("Object Grasped?"). Success if true, failure if false. Changes nothing |
| **Action** | green box | Does something ("One Hand Grasp"). Success if it worked, failure if not |

Slide 26: "Typically, there are also two **control flow nodes**."

| Control node | Symbol | Slide wording | Succeeds when | Fails when | Think of it as |
|---|---|---|---|---|---|
| **Sequence** | → | "where you execute the nodes one by one" | every child succeeded | a child fails (stop there) | AND, a checklist |
| **Selector (fallback)** | ? | "where you select the first **successful** node" | a child succeeds (stop there) | every child failed | OR, plan A else plan B |

```
        [->]  Sequence                         [?]  Selector (fallback)
       / |  \                                 / |  \
  Task1 Task2 ... TaskN                  Task1 Task2 ... TaskN
  run 1, then 2, then 3 ...              try 1; if it fails try 2; if it fails try 3 ...
  stop and FAIL at the first failure     stop and SUCCEED at the first success
```

Both run their children **left to right**, so left means higher priority.

"**Note that Task is an abstraction**": a "Task" under a control node can be a single action, a condition, or a whole sub-tree. This is what makes the tree modular: a sub-tree such as "find the object" can be reused anywhere.

(from Lab W12 Part II, slide 70) A third kind of node is the **decorator**: it sits on a branch and "gates" it, for example "run this branch only if the blackboard key SeeingPlayer is set". (extra) Other common decorators are the inverter (flip success and failure), the repeater and the cooldown.

Memory hook: **S**equence = **S**teps (all must pass). Selec**t**or = **t**ry until one works. Arrow → means "and then"; question mark ? means "which one?".

### 5.3 The slide example: fetching an object ★ (slide 24)

```
                               [Ø]   root
                                |
                              [->]   sequence
                 ______________/ \______________
                /                               \
              [?]                               [?]
             /    \                            /    \
   (Obj. Pos.     [?]                 (Object       [?]
    Retrieved)   / | \                 Grasped)    /    \
               /   |   \                          /      \
        [Search] [Search] [Search]         [One Hand]  [Two Hands]
        [on the] [in the] [in the]         [  Grasp ]  [  Grasp  ]
        [Floor ] [Drawers][Closet]
```

Read it in words: "To fetch the object, do two things in order. First, know where it is: if the position is already retrieved, fine; otherwise search the floor, else the drawers, else the closet. Second, hold it: if it is already grasped, fine; otherwise try one hand, else two hands."

The pattern **Selector[ condition, actions... ]** means "if the condition already holds, skip the work; otherwise do the work". It appears twice here and in most behaviour trees.

### 5.4 Tracing it ★ (slide 27)

> **How to read this.** To trace a tree, write the node you visit and the result it returns. Go down to the first child. When a node returns, tell its parent. A selector stops at the first success and skips the rest. A sequence stops at the first failure. Here "Obj. Pos. Retrieved" succeeds, so the three Search actions are skipped.

Slide 27: "consider the case where object position has already been retrieved, not grasped and can be grasp by one hand". The red arrows on the slide follow this order:

| Step | Node visited | Result | What happens next |
|---|---|---|---|
| 1 | Root Ø | – | runs its child, the sequence |
| 2 | Sequence → | – | runs its first child, the left selector |
| 3 | Left selector ? | – | runs its first child |
| 4 | Rule "Obj. Pos. Retrieved" | **success** | selector stops and returns success; the three Search actions are **skipped** |
| 5 | Sequence → | – | first child succeeded, so run the second child, the right selector |
| 6 | Right selector ? | – | runs its first child |
| 7 | Rule "Object Grasped" | **failure** | selector tries its next child, the inner selector |
| 8 | Inner selector ? | – | runs its first child |
| 9 | Action "One Hand Grasp" | **success** | inner selector succeeds, right selector succeeds, sequence succeeds |

"Two Hands Grasp" is never run.

A second case to practise (same tree): position not known, the object is in the drawers, and it needs two hands. Left selector: rule fails → inner selector: Search on the Floor fails → Search in the Drawers succeeds (Closet skipped) → left selector succeeds. Right selector: rule fails → inner selector: One Hand Grasp fails → Two Hands Grasp succeeds → done.

### 5.5 Pseudo-code ★

```
function Tick(node):
    switch node.type:
        case Rule:      return node.test() ? SUCCESS : FAILURE
        case Action:    return node.run()                    // SUCCESS or FAILURE
        case Sequence:
            for child in node.children:                      // left to right
                if Tick(child) == FAILURE: return FAILURE    // stop at the first failure
            return SUCCESS
        case Selector:
            for child in node.children:                      // left to right
                if Tick(child) == SUCCESS: return SUCCESS    // stop at the first success
            return FAILURE

every AI update:  Tick(root)
```

### 5.6 Behaviour tree in Unreal ★ (slide 28, and Lab W12)

Slide 28: "Let us also try to look at the behavior tree in Unreal". The screenshot shows:

```
                              [ROOT]
                                 |
                            [Selector]
                   ____________/ \____________
                  /                           \
   +------------------------------+   +------------------------------+
   | Blackboard Based Condition   |   | Blackboard Based Condition   |   <- decorators
   | (has seen player: NOT set)   |   | (has seen player: IS set)    |
   | Look Around   (Sequence)     |   | Chase Player   (Sequence)    |
   +------------------------------+   +------------------------------+
          |               |                          |
 [BTTask_RoamAround]   [Wait 2.0s]          [BTTask_ChasePlayer]
```

- The selector tries the left branch first. Its decorator lets it run only while the player has **not** been seen: roam, wait 2 seconds, repeat.
- When the blackboard value becomes set, the left branch is refused, and the selector falls through to the right branch: chase the player.
- The **Blackboard** is the tree's memory (Lab W12 Part II slide 62: "Behavior Tree = the AI's decision logic. Blackboard = its memory").

This is exactly what the W12 lab builds for the slime enemy (see Part 16).

### 5.7 Strengths, weaknesses, and FSM vs behaviour tree ★★

| Strengths | Weaknesses |
|---|---|
| Modular: a sub-tree is reusable and can be collapsed into one "Task" | More concepts to learn than an FSM |
| Priorities are visible: left = more important | Re-checking from the root every tick costs more than one FSM state |
| Adding a behaviour = adding a branch; no transition arrows to rewire | Awkward for pure "mode" logic where an FSM is natural |
| Scales to complex AI; designers can edit it visually | Still hand-authored: the NPC cannot invent a plan (GOAP can) |

| | FSM | Behaviour tree |
|---|---|---|
| Built from | States + transitions ("a node is a state and an edge is a condition") | Tasks + control nodes (sequence, selector) |
| Where the logic lives | On the arrows between states | In the shape of the tree |
| Adding one behaviour | New state plus arrows to and from many states ("N times as many states") | One new branch |
| Reuse | Hard | Easy (sub-trees; "Task is an abstraction") |
| Readability when large | "Quite cluttered" (slide 20) | Stays a tree |
| Memory of current activity | The current state | The running node, plus a blackboard |
| Best for | Few clear modes (ghost, door, simple enemy, animation) | Many layered behaviours (shooter enemies, companions, bosses) |

Slide 23 calls a behaviour tree "somewhat similar to hierarchical FSM": both group low-level behaviour under high-level behaviour.

Games: Unreal Engine has a built-in behaviour tree editor (slide 28). (extra) *Halo 2* made behaviour trees popular; most modern action games use them.

---

## Part 6 — Utility system (slides 29–31)

> **In plain words.** Some characters, such as a Sim, can do dozens of tasks. A utility system gives each task a score and picks the best. It can also use the scores as chances so that characters differ. The exam asks how an NPC picks a task in The Sims.
>
> **Words in this part.** *Utility* = a number showing how much a task is wanted now. *Score* = the utility number given to a task. *NPC* = non-player character, a character the computer controls. *Probability* = a chance from 0 to 1. *Multiplier* = a number you multiply by, bigger when a need is urgent. *Need* = something the character wants, such as sleep. *Personality* = fixed weights that make characters differ. *Sum* = all the scores added up. *argmax* = the item with the highest score. *Weighted random* = a random pick where a higher score is more likely.

### 6.1 The problem (slide 29)

"In Sims, or many simulation games, agents have **many possible tasks** to do. How can the tasks be picked?" The slide shows a theme-park game and *The Sims*: hundreds of visitors or a household of Sims, each with dozens of things they could do. An FSM or a tree with one branch per possible task would be huge.

### 6.2 The method ★ (slide 30)

"We consider that actions are driven by **utility**. Utility is measured by a **score**."

"To pick a task":

1. "First retrieve possible task for NPC"
2. "Give each task a score"
3. "Pick the task with highest score"
4. "Or rather, use the score as a **probability**"

### 6.3 Where the score comes from ★ (slide 31)

> **How to read this.** First add all scores to get the sum (9 + 7 + 6 + 5 + 4 = 31). To pick the best, choose the task with the highest score. To use scores as chances, divide each score by the sum: P(task) = score / sum. For example, toilet is 9/31 = 0.290. All the chances add up to 1.

"How to provide a score to a task? We need to consider how important the task is to the NPC":

- "Current needs"
- "'Personality'"
- "Determined by the designer"

The slide's picture labels objects in a Sims house with scores: **Bladder Score: 9** (toilet), **Hygiene Score: 7** (shower), **Energy Score: 6** (bed), **Social Score: 5** (another Sim), **Fun Score: 4**. Its text: "Bladder needs is most urgent, provides a multiplier. The toilet gets the most score, go to toilet. Hunger needs is the second most urgent, provides a multiplier. The fridge get the second most score."

So the score of a task = how much the object satisfies a need × a multiplier that grows as that need becomes urgent.

**Worked example with the slide's scores.**

```
Task              Score
Use toilet          9
Take shower         7
Sleep in bed        6
Talk to a Sim       5
Have fun            4
                   ---
Sum                31

Rule "pick the highest":   Use toilet (9).

Rule "score as a probability":   P(task) = score / sum of scores
    toilet   9/31 = 0.290
    shower   7/31 = 0.226
    bed      6/31 = 0.194
    talk     5/31 = 0.161
    fun      4/31 = 0.129        (the five add up to 1)
```

Why use the score as a probability? If every Sim always picked the top score, all Sims with similar needs would do the same thing at the same time and look like robots. Random choice weighted by score keeps them sensible but varied.

```
function PickTask(npc):
    tasks = GetPossibleTasks(npc)                       // step 1
    for t in tasks:
        t.score = t.baseValue * NeedMultiplier(npc, t.need) * npc.personality[t.need]   // step 2
    return argmax(tasks, score)                         // step 3
    // or: return RandomWeighted(tasks, weight = score) // step 4
```

(extra) A tiny example of the multiplier: if the fridge gives hunger +8 and the Sim's hunger urgency is 0.9, the score is 8 × 0.9 = 7.2; the same fridge for a Sim that has just eaten (urgency 0.1) scores 0.8.

| Strengths | Weaknesses |
|---|---|
| Handles many tasks without drawing a transition for each | Tuning the scores takes a lot of play-testing |
| Smooth, believable behaviour; needs change gradually | Harder to predict and debug than an FSM ("why did he do that?") |
| Easy to add a task: give it a score function | No built-in notion of a multi-step plan |
| Personality = different multipliers per character | |

Games: *The Sims* (slides 29–31) and park or city simulation games. (extra) Often combined with behaviour trees: utility picks *what* to do, a tree does *how*.

### 6.4 Choosing a decision-making technique ★

| Situation | Pick | One-line reason |
|---|---|---|
| A zombie that walks at the player | Rule-based | Two or three if-else lines are enough |
| Pac-Man ghost, a guard with patrol / chase / attack | FSM | Few clear modes, easy to draw and debug |
| A guard whose "combat" mode has its own sub-modes | Hierarchical FSM | Shared transitions are drawn once |
| Choice depends only on current facts, no memory needed | Decision tree | One path of questions |
| Shooter enemy with many layered behaviours | Behaviour tree | Modular, readable, priorities left to right |
| A Sim choosing among dozens of activities | Utility system | Score every task, pick the best or weighted random |
| NPC that must work out its own sequence of steps | GOAP (Part 11) | Planner finds the action sequence with A* |

---

## Part 7 — Pathfinding: the problem, the grid, and blind search (slides 32–37)

> **In plain words.** Pathfinding means finding a route from A to B around obstacles. First the map is cut into square cells and becomes a graph. Costs are 10 for a straight step and 14 for a diagonal step. Blind searches such as depth-first search are not good enough.
>
> **Words in this part.** *Pathfinding* = finding a route around obstacles. *Cell* = one small square of the map grid. *Grid* = rows and columns of cells. *Impassable* = cannot be walked on, such as a river. *Cost* = the price of one step. *Diagonal* = a step across a corner of a cell. *Corner cutting* = a diagonal step past a blocked cell; it is not allowed. *DFS* = depth-first search, always continue from the newest cell. *BFS* = breadth-first search, explore in rings of equal distance. *Stack* = a list where the newest item leaves first. *Queue* = a list where the oldest item leaves first. *Greedy best-first* = search that uses only the guess to the target. *Heuristic* = a quick guess, not an exact answer.

Section title on slide 32: "Pathfinding — **How to go where**".

### 7.1 What pathfinding is (slide 33)

"In games, we can often instruct an agent to move from A to B (e.g. Sims). Alternatively, the agent can also decide to go somewhere (come to you to fight you) by figuring out the path. **This is called pathfinding**." The pictures are a Sims house (the player clicks, the Sim walks around the furniture) and a medieval battle (soldiers find their own way to the enemy).

### 7.2 Naive "pathfinding" (slide 34)

"I know where the target is, I move to there. Terraria: the player is on the left, I move to the left."

```
function NaiveMove(me, target):
    if target.x < me.x:  me.x -= speed        // player is on the left, move left
    else:                me.x += speed
```

It costs almost nothing and works in an open 2D world. It fails the moment there is a wall or a river in the way: the zombie walks into the wall forever. (extra) In steering terms this is the "seek" behaviour of Part 17.

### 7.3 The formal problem ★ (slide 35)

"Let that we have a start **A**, and the target **B**. The goal is to find a **shortest (or lowest-cost) path** that go from A to B. There can be **impassable terrain** or path (e.g. single direction)." The picture shows A and B with a river between them and a curved path going round the end of the river.

### 7.4 Breaking the map into cells ★ (slide 36)

"To process the terrain, we break it into **cells**." The slide draws a grid over the map and, from one cell, eight pink lines to its eight neighbours, with the number **14**.

The numbers used on all the following slides are:

```
straight step (up, down, left, right)   costs 10
diagonal step                           costs 14      (10 × √2 = 14.14, rounded)

   14  10  14
   10  [c] 10
   14  10  14
```

The lecture grid, used for both Dijkstra and A*. Cells are named (column, row), column 1 on the left, row 1 at the top. `#` is the river (impassable).

```
       col   1   2   3   4   5   6   7   8   9
     row 1   .   .   .   .   #   .   .   .   .
     row 2   .   .   .   .   #   .   .   .   .
     row 3   .   .   A   .   #   .   B   .   .
     row 4   .   .   .   .   #   .   .   .   .
     row 5   .   .   .   .   .   .   .   .   .
     row 6   .   .   .   .   .   .   .   .   .
```

A = (3, 3), B = (7, 3). The only way across is under the river, through row 5 or row 6.

One more rule can be read off the red X marks on slides 48 and 54: **a diagonal step may not cut the corner of a blocked cell**. From (4, 4) the step down-right to (5, 5) is refused because it would clip the river cell (5, 4). The agent must go down first, then right.

Once the map is cells, it is a graph: each cell is a node, each allowed step is an edge with cost 10 or 14. Everything below is graph search.

### 7.5 Depth-first search, and why it is not enough (slide 37)

"Let us consider some of the classical algorithms we have. Not strictly DFS, but can see that it does not work well (**it can be a matter of luck**)."

The slide shows the search trying "up" first from A and then continuing up, away from B. Depth-first search (DFS) always continues from the **newest** cell it found, so it runs as far as it can in one direction before it backs up and tries another. If the first direction happens to lead to B, it is quick. If not, it wanders, and the path it finally returns is usually not the shortest.

```
function DFS(start, target):                 // (extra: standard form)
    stack = [start];  visited = {start}
    while stack is not empty:
        c = stack.pop()                      // newest first
        if c == target: return path
        for each walkable neighbour b of c not in visited:
            visited.add(b);  parent[b] = c;  stack.push(b)
```

(extra, beyond the slides) **Breadth-first search (BFS)** is the same code with a queue instead of a stack (oldest first). It explores in rings: all cells 1 step away, then all cells 2 steps away, and so on. It finds the path with the fewest steps, which is the shortest path only when every step costs the same. Dijkstra is the version of BFS that handles different step costs, which is why slides 39 to 57 are titled "Breath-first Search (Dijkstra's algorithm)".

| Algorithm | Which node is expanded next | Shortest path? | Slides |
|---|---|---|---|
| DFS | The newest one found (stack) | No, "a matter of luck" | 37 |
| BFS | The oldest one found (queue) | Only if all steps cost the same | name in titles 39–57 |
| Dijkstra | Smallest cost so far, D | **Yes** | 38–57 |
| Greedy best-first (extra) | Smallest guess to the target, H only | No | not on slides |
| A* | Smallest F = D + H | Yes, if H never overestimates | 58–76 |

---

## Part 8 — Dijkstra's algorithm (slides 38–57)

> **In plain words.** Dijkstra's algorithm finds the cheapest route. It always works on the unvisited cell with the smallest cost from the start, so its search spreads like a circle. It is always right but slow. The exam asks you to run it by hand.
>
> **Words in this part.** *Dijkstra's algorithm* = expand the unvisited node with the smallest distance from the start. *D(n)* = the cheapest known cost from the start to node n. *∞* = infinity, meaning not reached yet. *U* = the set of unvisited nodes. *Current node (c)* = the node being worked on now. *Neighbour* = a node joined to c by one step. *e* = the cost of one step. *Parent* = the node you came from. *Update* = replace a cost with a cheaper one. *Expand* = look at all neighbours of a node. *Radiates* = spreads outward in all directions. *Redundant* = more than needed. *Non-negative cost* = a cost that is zero or more.

### 8.1 The algorithm ★★ (slide 38)

> **How to read this.** D(n) is the cheapest known cost from the start to node n. Step 1: D(start) = 0 and every other node is ∞. Step 2: if the current node c is the target, stop. Step 3: for each neighbour b, work out D(c) + e, where e is the step cost. If this is less than D(b), replace D(b) and set the parent of b to c. Step 4: make the unvisited node with the smallest D the new current node, and go back to step 2.

"Alternatively, we can consider a breadth-first-search-like solution. We may consider using Dijkstra's algorithm."

The idea: keep, for every node, the cheapest known distance D from the start. Always work next on the unvisited node with the smallest D. Because nothing cheaper can still be waiting, that node's D is final.

"Dijkstra's algorithm step (simplified)", as on the slide:

1. "Consider starting node **s**. Set its distance D(s)=0. For all other nodes, add the to unvisited node set **U**, set distance as D(n)=∞. Set s as the current node **c**."
2. "Check if c is the target, if so, we end the loop and know that the cost is D(c)."
3. "Compute the distance of c's neighboring nodes **B**. The cost is **D(b) = D(c) + e**, where c is a visited node, b is a neighbor and e is the cost to move from c to b. If b has already been visited before, check if it is cheaper. If it cheaper, update all affected children nodes."
4. "In U, find a node the n with **cheapest D(n)** and set it as the new current node c. Repeat starting from step 2."

In plain words: (1) start = 0, everything else = ∞. (2) If the current node is the target, stop. (3) For each neighbour, try "my distance + step cost"; keep it if it is smaller than what the neighbour already has, and remember where it came from. (4) Move to the cheapest unvisited node. Repeat.

```
function Dijkstra(start, target):
    for each node n:  D[n] = infinity;  parent[n] = none
    D[start] = 0
    U = set of all nodes                              // unvisited
    while U is not empty:
        c = the node in U with the smallest D         // step 4
        if c == target: break                         // step 2
        remove c from U
        for each neighbour b of c that is still in U: // step 3
            if D[c] + cost(c, b) < D[b]:
                D[b] = D[c] + cost(c, b)
                parent[b] = c
    path = follow parent[] from target back to start, then reverse
    return path, D[target]
```

### 8.2 By hand on a graph ★★ (the graph on slide 75)

> **How to read this.** Each row is one step. The second column names the current node (the unvisited node with the smallest D). The third column lists "D(c) + e" for each neighbour and says whether it is better. The last column is the D table for nodes 1 to 9. Follow the parents back from the target to read the path. Remember: stop when the target is the current node, not when it is first seen.

Slide 75 gives a nine-node graph for Dijkstra. Start = node 1, target = node 9.

```
              2               1               7
     (1) ----------- (2) ----------- (5) ----------- (9)
      |  \            |            /                  |
      |    \ 5        | 3        / 1                  | 1
    2 |      \        |        /                      |
      |        \      |      /                        |
     (4) ----------- (3) ----------- (8) -------------+
      |       3       |       1       |
    2 |             1 |               | 3
      |               |               |
     (7) ----------- (6) -------------+
              2

Edges and costs:  1–2: 2   1–3: 5   1–4: 2   2–3: 3   2–5: 1   3–4: 3   3–5: 1
                  3–6: 1   3–8: 1   4–7: 2   5–9: 7   6–7: 2   6–8: 3   8–9: 1
```

| Step | Current c (smallest D in U) | Neighbours tried: D(c) + e | D table after the step (nodes 1..9) |
|---|---|---|---|
| 0 | – | start | 0, ∞, ∞, ∞, ∞, ∞, ∞, ∞, ∞ |
| 1 | 1 (D = 0) | 2: 0+2 = 2 ✓, 3: 0+5 = 5 ✓, 4: 0+2 = 2 ✓ | 0, 2, 5, 2, ∞, ∞, ∞, ∞, ∞ |
| 2 | 2 (D = 2) | 5: 2+1 = 3 ✓, 3: 2+3 = 5 (not cheaper than 5) | 0, 2, 5, 2, 3, ∞, ∞, ∞, ∞ |
| 3 | 4 (D = 2) | 7: 2+2 = 4 ✓, 3: 2+3 = 5 (not cheaper) | 0, 2, 5, 2, 3, ∞, 4, ∞, ∞ |
| 4 | 5 (D = 3) | 3: 3+1 = **4 < 5, update** ✓, 9: 3+7 = 10 ✓ | 0, 2, 4, 2, 3, ∞, 4, ∞, 10 |
| 5 | 3 (D = 4) | 6: 4+1 = 5 ✓, 8: 4+1 = 5 ✓ | 0, 2, 4, 2, 3, 5, 4, 5, 10 |
| 6 | 7 (D = 4) | 6: 4+2 = 6 (not cheaper than 5) | unchanged |
| 7 | 6 (D = 5) | 8: 5+3 = 8 (not cheaper than 5) | unchanged |
| 8 | 8 (D = 5) | 9: 5+1 = **6 < 10, update** ✓ | 0, 2, 4, 2, 3, 5, 4, 5, 6 |
| 9 | 9 (D = 6) | c is the target: **stop** | cost = 6 |

Path: follow the parents back from 9: 9 ← 8 ← 3 ← 5 ← 2 ← 1, so the path is **1 → 2 → 5 → 3 → 8 → 9** with cost 2 + 1 + 1 + 1 + 1 = **6**.

The slide lists the same result: "[1,2,5,9] = (2+1+7) = 10", "**[1,2,3,8,9] = (2+1+1+1+1) = 6**", "[1,3,8,9] = (5+1+1) = 7", "[1,4,7,6,8,9] = (2+2+2+3+1) = 10". (The bold label leaves out node 5, but its five-term sum and the red arrows on the slide go 1 → 2 → 5 → 3 → 8 → 9.)

Three things to notice, because they are where marks are lost:

- Ties (nodes 2 and 4 both at 2) can be taken in either order.
- Node 9 was first given 10 (step 4) and later improved to 6 (step 8). **Do not stop when the target is first seen. Stop when the target becomes the current node.**
- Node 3 was improved from 5 to 4. This is the slide's "check if it is cheaper".

### 8.3 On the grid (slides 39–56)

The slides run the same algorithm on the grid of 7.4, one expansion per slide. The current cell has a pink border. Each reached cell shows an arrow (the direction of the step that reached it) and its D.

| Slides | Current cell (D) | What is added |
|---|---|---|
| 39 | A (0) | the 8 neighbours: 10 for straight, 14 for diagonal |
| 40–41 | (4, 3) (10) | nothing: the three cells to its right are river, marked X |
| 42–43 | (3, 4) (10) | row 5: 24, 20, 24 |
| 44 | (2, 3) (10) | column 1: 24, 20, 24 |
| 45 | (3, 2) (10) | row 1: 24, 20, 24 |
| 46–47 | (4, 2) (14) | nothing new; river X |
| 48 | (4, 4) (14) | X on (5, 5): the diagonal would cut the river's corner |
| 49–50 | (2, 4), (2, 2) (14) | corners (1, 5) and (1, 1): 28 |
| 51 | (3, 5) (20) | row 6: 34, 30, 34 |
| 52 | (4, 5) (24) | **(5, 5) = 34**, the first cell past the end of the river; (5, 6) = 38 |
| 53 | (2, 5) (24) | (1, 6) = 38 |
| 54 | (5, 5) (34) | (6, 5) = 44, (6, 6) = 48; X on (6, 4): corner of the river again |
| 55 | (6, 5) (44) | (6, 4) = 54, (7, 4) = 58, (7, 5) = 54 |
| 56 | B reached | path highlighted in green |

The finished distance map (slide 56):

```
       col   1    2    3    4    5    6    7
     row 1   28   24   20   24   #
     row 2   24   14   10   14   #
     row 3   20   10   A    10   #    .    B
     row 4   24   14   10   14   #    54   58
     row 5   28   24   20   24   34   44   54
     row 6   38   34   30   34   38   48   58
```

(The slide prints 54 in cell (7, 6); the rule gives 44 + 14 = 58.)

The green path on slide 56: A → (3, 4) → (4, 5) → (5, 5) → (6, 5) → (6, 4) → B.

```
cost = 10 (down) + 14 (diagonal) + 10 + 10 + 10 (up) + 14 (diagonal) = 68
```

### 8.4 Why it "feels off" ★ (slide 57)

"**Feels off!** The search gradually **radiates outward**. We see that **a lot of the searching is redundant**."

The picture is a set of growing circles centred on A. Dijkstra knows nothing about where B is, so it spends as much effort going left, up and down as going toward B. In the grid above, every cell on the left side of the river is expanded (about 35 cells) before the target is reached.

| Strengths | Weaknesses |
|---|---|
| "Guarantees shortest path" (slide 76) | "Slower" (slide 76): it searches in every direction |
| Needs no heuristic; works on any graph with non-negative costs | Wasteful when there is a single known target |
| One run gives the distance from the start to **every** node (used by flow fields, Part 13) | |

Games: used when distances to many places are needed at once, such as flow fields and "Dijkstra maps" (slide 96).

---

## Part 9 — A* (slides 58–76)

> **In plain words.** A* is Dijkstra plus a guess of the distance still to go. It picks the cell with the smallest f, where f = g + h. It is faster because it heads toward the target. The exam asks you to run it by hand and to say when it is not shortest.
>
> **Words in this part.** *A\** = say "A star", a search that uses cost so far plus a guess. *Heuristic (H)* = a quick guess of the remaining cost to the target. *g* = exact cost from the start to this cell. *h* = guessed cost from this cell to the target. *f* = g + h, the estimated cost of the whole trip. *Manhattan distance* = horizontal steps plus vertical steps, no diagonals. *Euclidean distance* = the straight-line distance. *dx, dy* = the column difference and the row difference. *Tie-break* = the rule used when two cells have the same f. *Open list* = cells found but not yet expanded. *Closed list* = cells already expanded. *Admissible* = a heuristic that never guesses too high. *Overestimate* = guess more than the true cost. *Optimal* = the best possible, here the shortest.

### 9.1 Heuristic search ★ (slide 58)

"To go from one place to another, do you strictly use BFS or Dijkstra's algorithm? You probably look if you are at least **getting closer to the target** ← **Heuristic**."

The slide shows a street map with a destination pin and a photo of the building. A person walking there does not explore every street in rings. They head roughly toward the building. A **heuristic** is that rough sense of "how far is it still": a quick estimate, not an exact answer.

### 9.2 The algorithm ★★ (slide 59)

> **How to read this.** A* is Dijkstra with one change. Each neighbour b gets F(b) = D(c) + e + H(b). In short names: g = cost from the start, h = guess to the target, f = g + h. Always expand the open node with the smallest f, not the smallest g. Stop when the target is the current node. Use the same update rule as Dijkstra if a cheaper way to a node appears.

"In games, **we prefer the A\* algorithm** for path finding. Instead of using the shortest expected distance like Dijkstra's algorithm to determine the best candidate, it uses heuristics."

The four steps are Dijkstra's with two changes (in bold):

1. Start s: D(s) = 0, all others D(n) = ∞ and in the unvisited set U. Current c = s.
2. If c is the target, stop; the cost is D(c).
3. "Compute the **estimated distance F** of c's neighboring nodes B. The cost is **F(b) = D(c) + e + H(b)**, where c is a visited node, b is a neighbor and e is the cost to move from c to b. **H(b) is the heuristic cost.** If b has already been visited before, check if it is cheaper. If it cheaper, update all affected children nodes."
4. "In U, find a node the n with **cheapest F(n)** and set it as the new current node c. Repeat starting from step 2."

Slide 61 gives the short names used on the pictures: "**g = D(n) + e, and h = H(n)**". So:

```
g = cost of the path from the start to this cell      (exact, known)
h = estimated cost from this cell to the target       (a guess)
f = g + h = estimated cost of the whole trip through this cell

Dijkstra picks the smallest g.      A* picks the smallest f.
```

### 9.3 Which heuristic? ★ (slide 60)

> **How to read this.** Let dx be the number of columns between the cell and the target, and dy the number of rows. Manhattan: h = 10 × (dx + dy). Euclidean: h = 10 × √(dx² + dy²). For dx = 3 and dy = 2, Manhattan is 50 and Euclidean is 36.06. The slides use Manhattan and ignore walls.

"What should be the heuristic cost H? **It depends.** For 2D map, it can be distance: **Euclidean distance**, **Manhattan distance**."

```
Let dx = |column difference|, dy = |row difference|, cell size 10.

Manhattan:  H = 10 × (dx + dy)            walk along the grid lines, no diagonals
Euclidean:  H = 10 × √(dx² + dy²)         straight line, as the crow flies
```

Slide 60's example: A is 3 columns and 2 rows from B, and the slide shades the L-shaped route: "**Manhattan distance = 30 + 20 = 50**". For the same pair the Euclidean distance is 10 × √(3² + 2²) = 10 × √13 = 36.06.

The slides use Manhattan for every h value: obstacles are ignored when computing h.

### 9.4 The slide run on the grid ★★ (slides 61–74)

> **How to read this.** Each cell shows f (top left), g (bottom left) and h (bottom right). To check a cell: count its step cost from the parent to get g, count columns plus rows to B and multiply by 10 to get h, then add them for f. At each step expand the cell with the lowest f. On a tie, take the most recently added cell. If a cell is reached again more cheaply, update g, f and the parent.

Same grid as 7.4: A = (3, 3), B = (7, 3), river in column 5, rows 1 to 4. Each cell on the slides shows `f` (top left), `g` (bottom left), `h` (bottom right) and an arrow from its parent.

After expanding A (slide 61), with h = 10 × (columns to B + rows to B):

```
              col 2             col 3             col 4
  row 2   g14 h60 f74       g10 h50 f60       g14 h40 f54
  row 3   g10 h50 f60           A             g10 h30 f40
  row 4   g14 h60 f74       g10 h50 f60       g14 h40 f54
```

Check one: cell (4, 2) is one diagonal step from A, so g = 14. It is 3 columns and 1 row from B, so h = 10 × (3 + 1) = 40. f = 14 + 40 = 54.

| Step | Slides | Current (lowest f) | What happens |
|---|---|---|---|
| 1 | 61 | A | The 8 neighbours get the values above |
| 2 | 62–63 | (4, 3), f = 40 | River to the right: X. Its already-known neighbours are re-checked: (4, 2) via here would be g = 10 + 10 = 20, f = 60, worse than g = 14, f = 54, so **no update**. Same for the others (g = 24, f = 74 vs g = 10, f = 60) |
| 3 | 64–66 | (4, 4), f = 54 | New: (4, 5) g24 h50 f74; (3, 5) g28 h60 f88. X on (5, 5) (corner of the river) |
| 4 | 67 | (4, 2), f = 54 | Mirror image upward: (4, 1) g24 h50 f74; (3, 1) g28 h60 f88 |
| 5 | 68 | (3, 4), f = 60 | New: (2, 5) g24 h70 f94. **(3, 5) improved**: g 28 → 20, f 88 → 80 |
| 6 | 69 | (3, 2), f = 60 | New: (2, 1) f94. (3, 1) improved to g20 f80 |
| 7 | 70 | (2, 3), f = 60 | New: (1, 2) f94, (1, 3) g20 h60 f80, (1, 4) f94 |
| 8 | 71 | (4, 5), f = 74 | "**In case of tie, use most recently added**". New: (5, 5) g34 h40 f74; (5, 6) g38 h50 f88; (4, 6) g34 h60 f94; (3, 6) g38 h70 f108 |
| 9 | 72 | (5, 5), f = 74 | New: (6, 5) g44 h30 f74; (6, 6) g48 h40 f88 |
| 10 | 73 | (6, 5), f = 74 | New: (6, 4) g54 h20 f74; **(7, 4) g58 h10 f68**; (7, 5) g54 h20 f74; (7, 6) g58 h30 f88 |
| 11 | 74 | (7, 4), f = 68 | B is its neighbour: g = 58 + 10 = **68**. Path highlighted |

The path on slide 74: A → (4, 4) → (4, 5) → (5, 5) → (6, 5) → (7, 4) → B.

```
cost = 14 + 10 + 10 + 10 + 14 + 10 = 68
```

The same cost as Dijkstra's 68 (a different, equally short route). The difference is the work: A* expanded about a dozen cells, almost all of them on the way to B. Dijkstra expanded about 35, the whole left half of the map.

Two details worth remembering:

- Step 2 shows the heuristic being fooled: (4, 3) has the best f because it is closest to B in a straight line, but it is a dead end against the river. A* loses one expansion and recovers.
- Tie-break: when several cells share the lowest f, the slides take the **most recently added**. This keeps the search moving forward along one route (steps 8 to 10 all have f = 74).

### 9.5 A* on a general graph (slide 75, left)

"Of course, A* algorithm can also work for a graph. So long you can define the heuristic for said graph."

```
              2               3
     (S) ---------- (d) ---------- (e)
      |            h=4.5           h=2 \
  1.5 |                                 \ 2
      |                                  \
     (a) h=4                             (G)  goal
      |                                  /
    2 |                                 / 4
      |               3                /
     (b) ---------- (c) --------------+
     h=2            h=4
```

| Step | Open list with f = g + h (as printed on the slide) | Expand |
|---|---|---|
| 1 | f(a) = 1.5 + 4 = 5.5, f(d) = 2 + 4.5 = 6.5 | a |
| 2 | f(b) = 3.5 + 2 = 5.5, f(d) = 6.5 | b |
| 3 | f(c) = 6.5 + 4 = 10.5, f(d) = 6.5 | d |
| 4 | f(c) = 10.5, f(e) = 5 + 2 = 7 | e |
| 5 | f(G) = 7 + 0 = 7, f(c) = 10.5 | G: goal |

Result: S → d → e → G, cost 2 + 3 + 2 = 7. The search first went down the a, b branch because it looked promising (f = 5.5), then gave it up when c turned out expensive (10.5). The other route S → a → b → c → G would cost 1.5 + 2 + 3 + 4 = 10.5.

### 9.6 A* vs Dijkstra, and when A* fails ★★ (slide 76)

> **How to read this.** Compare the two searches by what they pick next: Dijkstra picks the smallest g and A* picks the smallest f = g + h. A* is guaranteed shortest only if h never exceeds the true remaining cost. In the failing example, h at A is 50 but the true cost is 44. If the tie at A goes to (4, 2), the cell that starts the real shortest route keeps f = 50 and is never expanded, so A* returns 50. (Which cell wins the tie depends on the order the neighbours were added; the lesson only shows that a wrong h can give a longer path.)

Slide 76, word for word:

- "Dijkstra's algorithm is **slower**, but **guarantees shortest path**"
- "A\* is **faster**, but only guarantees if the **heuristic cost is always lower than the actual cost**"

(The slide then plays two animations side by side on a map with an L-shaped wall: the Dijkstra search spreads in a circle, the A* search bulges toward the goal.)

A heuristic that never overestimates the true remaining cost is called **admissible** (extra: the term is not on the slide, the condition is). Why it matters: A* stops as soon as the target has the lowest f. If some cell on the truly shortest route was given an h that is too big, its f looks worse than it really is, it waits in the list, and A* may reach the target by a longer route first.

| | Dijkstra | A* |
|---|---|---|
| Picks next | smallest g (D) | smallest f = g + h |
| Knows where the target is | No | Yes, through h |
| Shape of the search | Circle around the start | Stretched toward the target |
| Speed | Slower | Faster |
| Shortest path | Always | Only if h never overestimates |
| Needs | Nothing extra | A heuristic that fits the map |
| h = 0 everywhere | (this is Dijkstra) | A* becomes Dijkstra |
| Best when | Many targets, or no good heuristic | One known target, which is the usual game case |

**A case where A\* fails, with the lecture's own rules** (checked by running both algorithms). Grid 4 × 3, one wall cell, straight = 10, diagonal = 14, no corner cutting, Manhattan heuristic, ties broken by most recently added:

```
       col   1   2   3   4
     row 1   B   .   .   .
     row 2   .   .   #   .
     row 3   .   .   .   A
```

- True shortest path (Dijkstra): A → (3, 3) → (2, 3) → (1, 2) → B = 10 + 10 + 14 + 10 = **44**.
- Manhattan h at A = 10 × (3 + 2) = 50, which is **more** than the true cost 44. The heuristic overestimates because Manhattan distance assumes no diagonal steps, but diagonal steps are allowed here.
- A* run: A's neighbours (3, 3) and (4, 2) both get g = 10, h = 40, f = 50. Suppose (4, 2) was added to the list last, so the tie goes to (4, 2). Then (4, 1) f = 50, (3, 1) f = 50, (2, 1) f = 50, and B is reached with g = **50**. Cell (3, 3), the start of the real shortest route, still sits in the list with f = 50 and is never expanded.
- A* returns 50, not 44. The path is valid but not the shortest.
- The lecture does not say in which order the neighbours of a cell are added to the list. If (3, 3) is added last instead, the tie goes to (3, 3) and A* happens to find 44. So with a heuristic that overestimates, the result depends on luck. That is what "not guaranteed" means.

(extra) For a grid with diagonal steps the safe choices are the Euclidean distance or the "diagonal distance" H = 14 × min(dx, dy) + 10 × |dx − dy|. With that heuristic the same run returns 44. On the lecture's big grid the Manhattan run happened to return the true optimum 68; the point of slide 76 is that this is not *guaranteed*.

(extra) Two more facts for MCQs: the bigger h is (while still not overestimating), the fewer cells A* expands; and using h alone, with no g, is "greedy best-first search", which is fast but not shortest.

### 9.7 Pseudo-code ★★

```
function AStar(start, target):
    open   = { start }                 // found but not yet expanded
    closed = { }                       // already expanded
    g[start] = 0
    f[start] = H(start, target)
    while open is not empty:
        c = node in open with the lowest f          // tie: most recently added
        if c == target:
            return BuildPath(parent, c)             // total cost = g[c]
        move c from open to closed
        for each walkable neighbour b of c that is not in closed:
            newG = g[c] + cost(c, b)                // 10 straight, 14 diagonal
            if b not in open or newG < g[b]:        // new, or a cheaper way to b
                g[b] = newG
                f[b] = newG + H(b, target)
                parent[b] = c
                add b to open
    return "no path"

function BuildPath(parent, n):
    path = [n]
    while parent[n] exists:  n = parent[n];  path.push_front(n)
    return path
```

| Strengths | Weaknesses |
|---|---|
| Much faster than Dijkstra for one target | Needs a heuristic that suits the map |
| Still shortest if h never overestimates | A bad (too large) h silently gives non-shortest paths |
| Works on grids, waypoint graphs, NavMeshes, even GOAP state graphs | One search per agent per target: expensive for huge crowds (use a flow field) |

Games: slide 59 says "In games, we prefer the A* algorithm for path finding". Unity's NavMesh system (Lab W11) uses it under the hood; the Lab W11 prototype codes it by hand; GOAP uses it to plan (Part 11).

---

## Part 10 — Hierarchical pathfinding (slides 77–80)

> **In plain words.** Searching a huge map cell by cell is slow. Hierarchical pathfinding groups cells into big blocks, searches the blocks first, then searches inside each block. It is like planning country, city, street. The path may be a little longer than the best one.
>
> **Words in this part.** *Hierarchical pathfinding* = search big blocks first, then small cells. *Block / cluster* = a group of cells treated as one piece. *Entry point* = an opening between two neighbouring blocks. *Coarse level* = the small graph of blocks or openings. *Fine level* = the full graph of single cells. *Locally* = inside one block only.

Slide 77: "It could be **slow to search cell by cell**. Thus, we can convert cells into grids" (meaning: group the small cells into bigger blocks). The picture is a wide map with A at the top left, B at the bottom right, a river and several trees.

Slide 78 draws yellow rectangles over the map. Open areas become one big block; around the trees the blocks are small. Slide 79 removes the cells and keeps only the blocks, with a speech bubble: "**Cost depends on how entered**". Crossing a big block is not one fixed cost: going in at the left edge and out at the right edge is far, going in and out at the same corner is short.

Slide 80: "You can also consider using the **entry points as nodes**. Then, you can compute the distance **locally**." The picture shows a maze cut into square clusters by blue lines. Red marks show the openings between neighbouring clusters. On the right, the openings have become the nodes of a small graph, and the numbers on its edges are the walking distances between openings inside one cluster.

```
Schematic of the idea on slide 80 (a small made-up map, four clusters)

Fine level:  every cell is a node

   +-----------+-----------+
   | . . . . . | . . # . . |        Coarse level: only the entry points (o) are nodes.
   | . # # . . o . . # . . |        Edges inside a cluster carry a locally computed distance.
   | . . # . . | . . . . . |
   +-----o-----+-----o-----+             o ---4--- o
   | . . . . . | . # . . . |             |         |
   | . . # . . o . # . . B |             3         5
   | A . # . . | . . . . . |             |         |
   +-----------+-----------+             o ---6--- o
```

How a search runs:

1. Search the **coarse** graph (blocks or entry points) from A's block to B's block. This graph is small, so the search is fast.
2. For each block on that route, search **cell by cell inside that block only**, from the entry point to the exit point.

(extra) Size of the saving: a 100 × 100 map has 10,000 cells. Cut into 10 × 10 clusters it has 100 clusters. The coarse search touches at most a few hundred nodes, and each local search at most 100 cells.

| Strengths | Weaknesses |
|---|---|
| Much faster on large maps | The result can be slightly longer than the true shortest path |
| Local distances can be computed once and stored | The clusters must be rebuilt when the map changes |
| The first part of the path is ready early, so the unit can start moving | More code and more memory |

Games (extra): large strategy and open-world maps. The idea is the same as planning a trip by "country → city → street".

---

## Part 11 — Goal-Oriented Action Planning, GOAP (slides 81–83)

> **In plain words.** In GOAP the developer lists goals and actions, and a planner finds the order of actions. The planner treats world states as nodes and actions as edges, then runs A*. The exam asks "the NPC must plan its own steps".
>
> **Words in this part.** *GOAP* = goal-oriented action planning, where the AI plans with A*. *Goal* = the world state the NPC wants. *World state* = a list of facts about the world. *Action* = one step that changes the world state. *Precondition* = what must be true before an action. *Effect* = what the action changes. *Plan* = the chain of actions that reaches the goal. *Planner* = the code that builds the plan. *Sensor* = code that fills in the world state. *Plan runner* = code that carries out the plan step by step. *Atomic* = one step that cannot be split.

### 11.1 The idea ★ (slide 81)

"Instead of the developer defining the logic of the AI, **we convert the logic of the AI as a path finding problem**."

In an FSM or a behaviour tree, the developer writes down which action follows which. In GOAP the developer only lists the **actions** the NPC can do and the **goal** it wants. A **planner** works out the order.

"First, the definitions":

- "**Goal**: The desired world state"
- "**Action**: An atomic behavior that changes the world state. It has **Preconditions** (what must be true to execute it) and **Effects** (how it changes the state)"
- "**Plan**: The sequence of actions generated to reach the goal."

The slide's top picture shows loose action bubbles (Sleep, Dodge, Activate Object, Goto Cover, Draw Weapon, Attack, Idle, Goto Point, Reload Weapon) and one line threading through some of them: **Starting State → Draw Weapon → Reload Weapon → Attack → Goal State**. The actions are not wired to each other in advance. The planner picked those three.

The bottom picture is the architecture: **Sensors** fill in the **World State** (a list of properties); the **Planner** takes the **Goal Set** and the **Action Set** and produces a chain of actions; the **Plan Runner** executes them one after another.

### 11.2 Planning as graph search ★ (slide 82)

> **How to read this.** Write the current world state and the goal. Find an action whose effect gives a fact the goal needs. Then ask what that action needs (its preconditions) and repeat. Stop when everything needed is already true now. Read the chosen actions from first to last to get the plan.

"In real-time, we need to update a thinking graph":

- "**Edge is action**"
- "**Node is world state**"
- "Cost *can* be the **number of actions**"
- "A planner constructs a graph by **working backward**."
- "**Use A\* to select the action sequence**"

```
   (Current State) --action--> (state) --action--> (state) --action--> (Goal)
            \                     ^                                     ^
             \--action--> (state)-+----------action---------> (state) --+
```

This is the state-space search of slide 6 again: the "map" is made of world states instead of places.

**Worked example** (built from the slide's picture; the preconditions are filled in to make it concrete):

```
World state now:   weaponDrawn = false,  weaponLoaded = false,  enemyDead = false
Goal:              enemyDead = true

Action          Preconditions                        Effects
Draw Weapon     weaponDrawn = false                  weaponDrawn = true
Reload Weapon   weaponDrawn = true                   weaponLoaded = true
Attack          weaponDrawn = true, weaponLoaded     enemyDead = true
Goto Cover      (none)                               inCover = true
```

Working backward from the goal:

1. Which action has the effect `enemyDead = true`? **Attack**. It needs weaponDrawn and weaponLoaded.
2. Which action gives `weaponLoaded`? **Reload Weapon**. It needs weaponDrawn.
3. Which action gives `weaponDrawn`? **Draw Weapon**. Its precondition is already true now. Stop.

Plan = Draw Weapon → Reload Weapon → Attack, cost 3 actions. "Goto Cover" is not in the plan because it does not help reach this goal. If the NPC already holds a loaded weapon, the same planner returns the one-step plan "Attack" with no extra code.

```
function Plan(currentState, goal, actions):
    // A* over world states. Node = world state, edge = action, cost = 1 per action (or a cost per action)
    search backward from goal:
        pick the open state with the lowest f = (actions so far) + (number of unmet conditions)
        if all its conditions hold in currentState: return the chain of actions
        for each action whose effects satisfy an unmet condition:
            new state = this state with that condition replaced by the action's preconditions
            add it to the open list
    return "no plan"
```

Slide 83, "GOAP in action": a screenshot from a small platform game where the planned action list is printed next to the characters. Slide 109 links a GDC talk on GOAP "for your own reading".

| Strengths | Weaknesses |
|---|---|
| NPCs find their own, sometimes surprising, solutions | Planning costs CPU, and must be redone when the world changes |
| Adding an action = adding one entry; no arrows or branches to rewire | Hard to predict and to debug: less "designable" |
| The same action set serves many goals and many NPC types | Needs a carefully modelled world state |

Games (extra): *F.E.A.R.* is the classic GOAP game; the technique was later used in *Middle-earth: Shadow of Mordor* and others.

---

## Part 12 — Navigation meshes and path smoothing (slides 84–92)

> **In plain words.** A navigation mesh covers the walkable floor with a few convex polygons instead of many squares. A* runs on those polygons. Path smoothing then removes waypoints so the walk is straight. The exam asks you to explain what a NavMesh is and how an agent uses it.
>
> **Words in this part.** *Navigation mesh (NavMesh)* = the walkable floor cut into polygons. *Polygon* = a flat shape with straight sides. *Convex* = no dents; any two inside points join by a line that stays inside. *Concave* = a shape with a dent. *Bake* = build the NavMesh from the level before play. *Path smoothing* = delete waypoints you can skip in a straight line. *Waypoint* = one point along a path. *Funnel / string pulling* = pull the path tight like a string. *NavMeshAgent* = the Unity component that walks on the NavMesh. *NavMeshObstacle* = a moving object that agents avoid. *OffMeshLink* = a link joining two pieces of NavMesh, such as a jump. *Walkable* = can be stood on.

### 12.1 From squares to polygons ★★ (slides 84–85)

Slide 84: "Aside from squares, can we consider other shapes? Yes! We have seen it already! Aside from squares we can use **Navigation Meshes**." (The picture is the blue NavMesh over the maze from Lab W11.)

Slide 85:

- "Note that each segment of the mesh is always **convex**."
- "A fancy term meaning that all points in the convex shape can be connected via a straight line without going out of the shape. Inversely, if that is not true, we call it a **concave** shape."
- "The convex shape provides us with **walkable area**."

```
   convex                              concave (it has a dent)
     __________                         ______          ______
    /          \                       |      \        /      |
   /  a------b  \                      |   a . .\. . ./. . b  |
   \            /                      |         \    /       |
    \__________/                       |          \  /        |
                                       |___________\/_________|
   the straight line a-b               the straight line a-b crosses the dent,
   stays inside the shape              so part of it is outside the shape
```

Why convex matters: inside one convex polygon an agent can walk in a straight line from any point to any other point and never leave the walkable area. So no pathfinding is needed inside a polygon. Pathfinding is only needed to choose **which polygons** to pass through.

A NavMesh compared with a grid:

| | Grid | Navigation mesh |
|---|---|---|
| Node | One small square cell | One convex polygon (any size) |
| Open hall | Hundreds of cells | One polygon |
| Number of nodes | Large | Small, so the search is faster |
| Fits slopes, stairs, odd shapes | Poorly | Well (it lies on the 3D floor) |
| Built | Trivially | By "baking" from the level geometry (Lab W11) |
| Path quality | Zig-zag along 8 directions | Any angle, after smoothing |

### 12.2 Running A* on a NavMesh ★ (slide 86)

- "Navigation mesh is **just a representation of walkable areas**."
- "There are multiple ways to apply A* on it."
- "The most direct way is to use the **center of an area as a node**."
- "Alternatively, you can use **corners and the center of edges** as well."

The slide draws three polygons twice. On the left, the path from A to B is forced through the centre of the big middle polygon, a clear detour. On the right, the node is a point on the shared boundary, and the path A → boundary point → B is much shorter.

```
  Node = centre of the polygon              Node = point on the shared corner / edge

  +-------+------------------+              +-------+------------------+
  | A     |                  |              | A     |                  |
  |   `-. |                  |              |  \    |                  |
  |      `-.------ (c)       |              |   \   |                  |
  +-------+-------/----------+              +----(o)+------------------+
  |           .--'           |              |    /                     |
  | B  ----.-'               |              | B /                      |
  +--------------------------+              +--------------------------+
  A -> c -> B: a detour through the         A -> o -> B: almost straight
  middle of the big polygon
```

### 12.3 The problem, and path smoothing ★★ (slides 87–91)

> **How to read this.** Start at the first point of the path. Look at the last point and ask: can I walk straight there without leaving the walkable area? If not, try the point before it, and so on. When a straight line works, keep that point and delete all points in between. Start again from that point. Repeat until you reach the end.

Slide 87: "Here, we show another example of using a navigation mesh. **What problem do we have here?**" The picture is a NavMesh of streets around building blocks. Red dots mark the nodes (corners and edge midpoints). The path from "start" to "end" (yellow) hops from node to node, so it wiggles up and down along an open, straight corridor.

The problem: the path is correct on the graph but **not straight**. A character following it would weave for no reason.

Slides 88–91: "We can **gradually remove redundant points**." A blue straight line starts at "start" and is stretched to a later and later node of the yellow path. Each time the straight line still lies on walkable ground, the nodes in between are dropped. By slide 91 the blue line runs straight from start to the node just below "end".

```
Before:   start o---o       o---o
                     \     /     \
                      o---o       o---o end      6 waypoints, zig-zag

After:    start o-------------------------o end  2 waypoints, straight
          (allowed because the straight line never leaves the walkable area)
```

```
function SmoothPath(path):
    result = [ path[0] ]
    i = 0
    while i < last index:
        j = last index
        while j > i + 1 and not WalkableStraight(path[i], path[j]):   // ray stays on the NavMesh?
            j = j - 1
        result.add(path[j])          // skip every point between i and j
        i = j
    return result
```

(extra) Real engines do this with the "funnel" or "string pulling" algorithm: imagine pulling the path tight like a string through the corridor of polygons.

### 12.4 How an agent uses a NavMesh: the whole pipeline ★★

1. **Bake**: the engine analyses the level geometry and builds the mesh of convex walkable polygons, shrunk away from walls by the agent's radius (Lab W11: "there are gaps between the walkable part and the walls").
2. **Locate**: find the polygon that contains the agent and the polygon that contains the destination.
3. **Search**: run A* on the graph whose nodes are polygons (or their corners and edge midpoints) to get a chain of polygons.
4. **Smooth**: remove redundant points to get straight segments.
5. **Steer**: the agent (Unity's NavMeshAgent) moves along the path each frame, at its speed, avoiding other agents and moving obstacles.

### 12.5 The map is a graph ★ (slide 92)

- "Remember, the 2D map is just for us to better understand how the algorithms work."
- "**Ultimately, the map is a graph.**"
- "Inversely, it means that as long as you can frame some into a graph, you can apply the pathfinding algorithms."

Left picture: Unity's own NavMesh diagram with four labels, which are the four terms of Lab W11:

| Label | What it is |
|---|---|
| **NavMesh** | The blue walkable surface |
| **NavMeshAgent** | The character (blue cylinder) that walks on it |
| **NavMeshObstacle** | A box (orange) that agents must avoid; it can move |
| **OffMeshLink** | A curved line joining two separate pieces of NavMesh, such as a drop or a jump (called NavMesh Link in the lab) |

Right picture: a grand-strategy game whose map is made of provinces. Each province is a node and each border is an edge, so armies are routed with the same algorithms even though nothing is a square grid.

---

## Part 13 — Many agents: agent size and flow fields (slides 93–98)

> **In plain words.** For a crowd that shares one target, running A* for each unit is too slow. A flow field fills outward from the target once and stores an arrow in every cell. Each unit follows the arrow under it. The exam asks which technique suits thousands of units.
>
> **Words in this part.** *Agent size* = how many cells wide the unit is. *Passable* = can be walked through. *Flood fill* = spread outward from a start cell step by step. *Flow field* = a grid where each cell holds a direction toward the target. *Dijkstra map* = another name for a flow field. *Distance field* = a grid holding each cell's distance to the target. *Iteration* = one round of a repeated step. *Racing line* = the best path around a track. *Velocity* = speed with a direction.

### 13.1 Bigger agents on a grid (slides 93–94)

Slide 93: "How can we handle situation when we have **multiple agents walking together**?" (picture: an army marching in formations).

Slide 94: "For a grid-based system, we can use a **larger shape** (e.g. larger square). We can still use the **same pathfinding algorithm**. Each **node is now the center of the larger shape**. The larger shape is used for **checking is it is passable**."

The slide shows a pink 3 × 3 square centred on A, then the same square shifted down, then down again until it can pass under the river.

```
   . . . . # . . .         A group that is 3 cells wide cannot use a gap that is 1 cell wide.
   . P P P # . . .         Rule: a cell is passable for the group only if the whole 3 × 3
   . P A P # . B .         square centred on it is free of obstacles.
   . P P P # . . .         Run the same A* with this stricter "passable" test.
   . . . . . . . .
```

### 13.2 Flow field ★★ (slides 95–97)

> **How to read this.** Step 1: put 0 at the target and flood outward. Each cell gets its neighbour's number plus the step cost, so every cell holds its distance to the target. Walls get no number. Step 2: in every cell, point to the neighbour with the smallest number. A unit reads the arrow under it and steps that way each frame.

Slide 95: "But what about this?" with a picture of thousands of units swarming a castle. Running A* once per unit is far too slow, and they all want to reach the same place anyway.

Slide 96:

- "Previously, we try to figure out how to go from a source to a target."
- "Now, we perform **flood fill** to get the distance **from a target** we want to move to."
- "The distances/directions of the field are called a **flow field (or Dijkstras Maps)**."

Slide 97: "We use a variant Dijkstra algorithm which **expands from the target**. It is sometime referred to as **Dijkstra flood filling algorithm**." Four screenshots show the fill after 50, 250, 1000 and 2500 iterations, spreading outward from the target and flowing around rocks.

The picture on slide 96 is a grid with the target marked x in the middle, black obstacle cells, and every other cell labelled 1, 2, 3, 4, 5: its number of steps from the target, going around the obstacles.

**Worked example** (5 × 3 grid, target T, wall #, steps up/down/left/right cost 1):

```
Step 1: flood fill outward from T             Step 2: in every cell, point to the neighbour
        (distance field)                              with the smallest number (flow field)

        7   6   #   2   1                             >   v   #   >   v
        6   5   #   1   T                             >   v   #   >   T
        5   4   3   2   1                             >   >   >   >   ^
```

Check one cell: the top-left cell has distance 7. Its neighbours have 6 (right) and 6 (below), so either arrow is correct. Any unit, anywhere, just reads the arrow under its feet and steps that way. It will arrive by a shortest route.

```
function BuildFlowField(target):
    for each cell: dist[cell] = infinity
    dist[target] = 0
    queue = [target]
    while queue is not empty:                      // flood fill = Dijkstra from the target
        c = queue.pop_front()
        for each walkable neighbour n of c:
            if dist[c] + cost(c, n) < dist[n]:
                dist[n] = dist[c] + cost(c, n)
                queue.push_back(n)
    for each walkable cell c:                      // turn distances into directions
        flow[c] = direction from c to its neighbour with the smallest dist

each unit, each frame:   velocity = flow[cell under the unit] * speed
```

| | A* per agent | Flow field |
|---|---|---|
| Work | One search per agent | One flood fill per **target**, shared by all agents |
| Good for | A few agents with different targets | Hundreds or thousands of agents with the same target |
| Memory | A path per agent | One number and one direction per cell |
| When the target moves | Re-search that agent | Rebuild the whole field |

Games (extra): large-scale strategy games with huge unit counts (for example *Supreme Commander 2* and *Planetary Annihilation*), horde games, and tower-defence enemies walking to the base.

### 13.3 Flow field for a racing game (slide 98)

"You first assign a **best path**. Then calculate the flow field to keep the NPC cars **close to the best path** as possible."

Three pictures of one corner of a track: the plain track; the same with a green racing line; the same covered in blue arrows that all lead onto and along the green line. Here the "target" of the flood fill is the whole racing line. A car that is pushed off the line just follows the arrows under it and drifts back, with no path search at all.

---

## Part 14 — Influence maps (slides 99–103)

> **In plain words.** An influence map turns a battlefield into a grid of numbers. My units add positive numbers and enemy units add negative numbers around them. Three maps made from these numbers tell a strategy AI where to defend, attack and expand. The exam asks for the formulas.
>
> **Words in this part.** *Influence* = the number an object adds to nearby cells. *Extrude* = push outward onto the cells around. *Fall-off* = influence gets smaller as distance grows. *I₊* = say "I plus", my total influence in a cell. *I₋* = say "I minus", the opponent's total influence. *I_Δ* = say "I delta", the influence map I₊ − I₋. *Δ (delta)* = a Greek letter, here only a label. *Influence map* = shows who controls each cell. *Tension map* = I₊ + I₋, how much force from both sides is there. *Vulnerability map* = tension minus influence. *RTS* = real-time strategy game. *Front line* = where the two sides meet. *Heat map* = a picture that colours cells by number.

### 14.1 The question (slide 99)

"**How can AI be strategic?** How can an AI see the placements of soldiers and defensive structures?" (pictures: a base-building game under attack and a large real-time strategy battle).

Pathfinding answers "how do I get there". Strategy first needs "where should I go". An influence map gives the AI a picture of the battlefield as numbers.

### 14.2 Influence ★ (slide 100)

- "To represent influence"
- "Define that each object will **extrude influence**."
- "The object can be anything: building, soldier…"
- "Each object can have their value: **my stuff → positive value, enemy stuff → negative value**"

Left picture: one unit (black dot) on a grid. The cells around it are bright orange and fade with distance in square rings. Right picture: the same plus an enemy unit (white dot) whose cells are blue. Between them is a dark band where the two cancel.

```
One unit of strength 4, losing 1 per cell of distance (extra: any fall-off rule works):

   1  1  1  1  1  1  1
   1  2  2  2  2  2  1
   1  2  3  3  3  2  1
   1  2  3 [4] 3  2  1
   1  2  3  3  3  2  1
   1  2  2  2  2  2  1
   1  1  1  1  1  1  1
```

The influence of a side at a cell is the sum of the influence of all its objects there.

### 14.3 The three maps ★★ (slide 101)

> **How to read this.** I₊ is my total influence in a cell and I₋ is the opponent's. Influence map: I_Δ = I₊ − I₋. A positive number means I control the cell. Tension: T = I₊ + I₋. Vulnerability: T − I_Δ. For one cell with I₊ = 5 and I₋ = 3: I_Δ = 2, T = 8, vulnerability = 8 − 2 = 6.

The slide's definitions, in a table:

| Map | Symbol | Slide definition |
|---|---|---|
| My Influence | I₊ | "All Influence coming from my objects (e.g. units, buildings)" |
| Opponent Influence | I₋ | "All influence coming from opposing objects" |
| **Influence map** | I_Δ | "My Influence − Opponent Influence" = **I₊ − I₋** |
| **Tension map** | T | "My Influence + Opponent Influence" = **I₊ + I₋** |
| **Vulnerability map** | | "Tension map − Influence map" = **T − I_Δ** |

What each one tells you:

- **Influence map**: who controls a cell. Positive = mine, negative = the enemy's, near zero = the border. (Orange and blue areas in the left picture.)
- **Tension map**: how much total force is around a cell, from both sides. High in the middle of a battle. (Bright yellow centre in the middle picture.)
- **Vulnerability map**: where there is tension that I do not control. (In the right picture the bright band lies along the front line between the two sides.)

**Worked example**: five cells in a row from my base (cell 1) to the enemy base (cell 5).

```
Cell                      1     2     3     4     5
I₊ (mine)                 8     4     2     1     0
I₋ (opponent)             0     1     2     4     8
Influence  I₊ − I₋        8     3     0    −3    −8      I control 1–2, enemy controls 4–5, border at 3
Tension    I₊ + I₋        8     5     4     5     8
Vulnerability T − I_Δ     0     2     4     8    16      (slide formula)
```

Cell 3: I_Δ = 2 − 2 = 0, T = 2 + 2 = 4, vulnerability = 4 − 0 = 4.

(extra) Taken literally, T − I_Δ = (I₊ + I₋) − (I₊ − I₋) = 2 × I₋, which only measures the enemy. The usual form of this formula subtracts the *size* of the influence: vulnerability = T − |I_Δ|. For the row above that gives 0, 2, 4, 2, 0: highest exactly at the contested border, which is what the slide's picture shows (a bright band along the front line). In an exam, write the slide's formula "Tension map − Influence map" and add that it is high where both sides are strong and neither clearly controls the cell.

### 14.4 Making decisions with the maps ★★ (slide 102)

> **How to read this.** Read the table as "what I want to do, and where". Hide vulnerable things where vulnerability is lowest. Build defences where vulnerability is highest. Send soldiers where tension is highest. Expand where tension is lowest and I have a slight advantage. Hook: V-low = hide, V-high = defend, T-high = fight, T-low = grow.

"What can I do with influence maps? **Make decisions!**"

| Decision | Where (slide wording) |
|---|---|
| Place vulnerable objects (workers, resource buildings) | "where my vulnerability is **lowest**" |
| Build defensive buildings | "where my vulnerability is **highest**" |
| Send soldiers | "to where **tension** is **highest**" |
| Expand | "to where tension is **lowest** and I have **slight advantage** in terms of influence (or according to strategy)" |

The slide also shows the three maps before and after units move: as the armies meet along a diagonal line, the influence map splits into an orange and a blue half, and the vulnerability map shows a bright diagonal band on the front.

Memory hook: **V-low = hide, V-high = defend, T-high = fight, T-low = grow.**

Slide 103: "With influence map, you can already get some interesting result. For example, the blue capsule is trying to **sneak attack** the large red cube." The picture shows a red and blue heat map and a walled level. The blue units choose a route through cells with little red influence, so they go around the defenders instead of straight at them. (extra) This is done by adding the enemy influence of a cell to its movement cost in A*.

```
function BuildInfluence(objects):
    for each cell: mine[cell] = 0; theirs[cell] = 0
    for each object o:
        for each cell c within o.range:
            v = o.strength * falloff(distance(o, c))
            if o is mine: mine[c] += v  else: theirs[c] += v
    for each cell c:
        influence[c]     = mine[c] - theirs[c]
        tension[c]       = mine[c] + theirs[c]
        vulnerability[c] = tension[c] - influence[c]
```

| Strengths | Weaknesses |
|---|---|
| Turns a messy battlefield into simple numbers the AI can compare | Must be recomputed as units move (usually a few times per second, at low resolution) |
| One map serves many decisions (attack, defend, expand, sneak) | Says *where* is good, not *how* to act there |
| Easy to visualise and debug as a heat map | Quality depends on tuning strengths and fall-off |

Games (extra): real-time strategy and colony games of the kind pictured on slide 99.

---

## Part 15 — Reinforcement learning, and the case study (slides 104–110)

> **In plain words.** Reinforcement learning trains a neural network by trial, error and reward. It can learn to drive, but it is hard to design and costly. This part also gives a case study: build the AI of a cover shooter by combining the earlier tools.
>
> **Words in this part.** *Reinforcement learning* = learning by trying actions and getting rewards. *Neural network* = a learning model made of many linked numbers. *Reward* = a number that says an action was good or bad. *Generation* = one round of training or one group of candidates. *Observation* = what the agent senses. *Genetic algorithm* = keep the best candidates and copy them with small changes. *Fitness function* = one number scoring how well a candidate did. *Case study* = a worked example from a real game. *Cover shooter* = a game where you hide behind objects and shoot.

### 15.1 Reinforcement learning (slides 104–106)

Section title: "Reinforcement Learning — **Applying modern AI to 3D space**".

- Slide 105: "Training a network to use a race car" (a Unity Machine Learning video of karts on a track).
- Slide 106: "Training a network to use an avatar to complete a level" (two frames: "GEN 1", where the avatar lies face down at the start, and "GEN 1564", where it runs across the obstacle course).

The slides only show the two videos. The idea in plain words (extra, beyond the slides):

```
        observation (what the agent senses)
  +---------------------------------------------+
  |                                             v
[ Game world ]                              [ Agent = neural network ]
  ^                                             |
  +---------------------------------------------+
        action (steer, accelerate, jump)
        reward (a number: +1 for progress, −1 for crashing)
```

The agent tries actions, gets rewards, and its network is adjusted so that actions leading to more reward become more likely. After thousands of attempts ("generations" on slide 106) it drives or runs well. Nobody wrote rules for it: the behaviour is learned.

Link it back to slides 4 and 8:

| Strengths | Weaknesses |
|---|---|
| Can learn skills that are very hard to hand-code (driving, physics-based running) | **Not designable**: you cannot simply tell it "be a little less aggressive" (slide 4) |
| Can become very strong | Training takes a long time and a lot of computing (cost, slide 8) |
| Useful for automated play-testing and for opponents in racing or fighting games | Unpredictable; may learn to exploit bugs; "always wins" is not fun |

(extra) A related technique from the 2023-24 paper is the **genetic algorithm**: keep a population of candidate controllers, score each with a **fitness function** (for a level-running avatar: distance travelled toward the goal, plus a bonus for finishing, minus time or falls), keep the best, copy them with small random changes, and repeat generation after generation. The fitness function plays the same role as the reward: it is the designer's only way to say what "good" means.

### 15.2 Case study: third-person shooter ★ (slides 107–108)

Slide 108 shows a cover-based third-person shooter and asks: "**How can we make the AI for this game?**" No answer is given on the slide. A full answer is in "How this gets examined", question 8.

### 15.3 References and closing (slides 109–110)

"References (For your own reading)": the Dijkstra and A* grid pictures come from a Cornell game course; a flow field implementation video; a GDC talk on GOAP. Low priority.

---

## Part 16 — The labs: Unity Navigation (W11) and Unreal Animation and Simple AI (W12)

> **In plain words.** These are the two lab sessions that build the lecture's ideas. In Unity you bake a NavMesh and code a small A*. In Unreal you build a slime enemy with a behaviour tree. The exam can use lab terms in short questions.
>
> **Words in this part.** *Unity / Unreal* = two game engines. *NavMesh Surface* = the Unity component that owns and bakes the NavMesh. *Step Height* = the tallest step an agent can climb. *Cost Modifier* = a number that makes a link more or less attractive. *Priority queue* = a list that always gives the cheapest item first. *Blackboard* = the tree's memory in Unreal. *AI Controller* = the brain object that runs a behaviour tree. *Decorator* = a gate on a branch. *Observer Aborts* = lets a decorator stop a running branch. *Pawn Sensing* = the Unreal part that sees the player. *Blend Space* = a mix of animation clips by speed. *Animation Blueprint* = the graph that drives character animation. *Montage* = an animation clip played on demand. *Gizmo* = a coloured debug shape in the editor.

### 16.1 Lab W11 — Navigation (Unity) ★

Question of the lab (slide 3): "without human guidance, how can a computer move an agent from one point to another?" Two halves: Unity's **NavMesh**, then a hand-written **A\*** prototype.

**What is built, first half (slides 7–29).** A maze of cubes, a cylinder player that walks to wherever you click, two staircases, a gap bridged by a link, and a moving obstacle.

| Step | What you do | Concept |
|---|---|---|
| Install | Package Manager → "com.unity.ai.navigation" | "NavMesh is not part of default package" |
| **NavMesh Surface** | GameObject → AI → NavMesh Surface | The component that owns and bakes the NavMesh |
| Agent settings | Radius 0.25, Step Height 0.15 | The NavMesh is built *for an agent of this size* |
| Layers | Put the player on a "Character" layer and untick it in Include Layers | Otherwise the player itself is baked as an obstacle and "is not on walkable ground" |
| **Bake** | Select the surface, press Bake | "The blue part is the walkable part" |
| **NavMeshAgent** | Add to the player | The component that finds a path and walks it |
| Click to move | Ray from the camera through the mouse; `agent.SetDestination(hit.point)` | Ray cast + pathfinding in two lines |
| **NavMesh Link** | GameObject → AI → NavMesh Link, placed at the gap, re-bake | Joins two separate NavMesh pieces (the OffMeshLink of slide 92) |
| Cost Modifier | Set on the link | A higher cost makes the agent prefer the long walkable route |
| **NavMeshObstacle** | Add to a moving cube | Agents react to a moving object without a re-bake |
| Re-bake by code | `NavMeshSurface.BuildNavMesh()` | Rebuild the mesh at run time |

The core of the Player script (slide 16):

```
if (Input.GetMouseButtonDown(0)) {
    Ray r = cam.ScreenPointToRay(Input.mousePosition);   // ray where the user is clicking
    RaycastHit hit;
    if (Physics.Raycast(r, out hit))
        agent.SetDestination(hit.point);                 // NavMeshAgent does the rest
}
```

The lab's questions, with answers:

- "Notice there are **gaps** between the walkable part and the walls. How can we make the gap smaller?" The mesh is pulled back from walls by the agent's radius, so that the agent's body does not clip the wall. Reduce the agent **Radius** in the agent settings and bake again.
- "Notice that **only one staircase can be crossed**. Why?" The staircase with taller steps has steps higher than the agent's **Step Height** (0.15), so the baker does not connect them. "Will NavMesh work with uneven surface?" Yes, as long as steps are within Step Height and slopes within the maximum slope.
- "How can we **re-bake** the NavMesh procedurally?" Call `BuildNavMesh()`. "Is it a good approach with this exercise? Actually no." Re-baking the whole mesh for one small change is slow. Better options here are a NavMeshObstacle that blocks that part, or the "NavMeshModifierVolume" the slide points to. Re-baking "is suitable for procedurally generated map".
- "What is the difference between A\* algorithm and Dijkstra's algorithm?" (slide 31, the same picture as lecture slide 75). See 9.6.
- "**NavMesh** and **A\***: What are their differences? Can we mix them together?" (slides 47, 49). They are different kinds of thing. A NavMesh is a **representation** of the walkable space (it gives the graph). A* is a **search algorithm** that runs on a graph. They are meant to be mixed: A* runs on the NavMesh's polygons (lecture slide 86).

**What is built, second half (slides 30–46): an A\* prototype "for learning only".**

- `AStarMap` creates a 10 × 10 board of `AStarNode` cubes and links each node to its **4 neighbours** (right, left, up, down).
- The step cost (`computeDistance`) is the flat distance plus `heightDifference × heightCostMultiplier`. If the height difference is more than `maxHeightDifference` (0.5) the cost is **infinity**: the step is impassable. Students raise or lower nodes by hand to make walls.
- The heuristic is the **straight-line (Euclidean) distance** to the target: `(to.position − nbr.position).magnitude`.
- Each node stores `distance` (g), `heuristicCost` (f = g + h) and `from` (its parent).
- The open set is a list kept sorted by `heuristicCost`; the comment says "you should use a better data structure", a **priority queue**.
- When the target is taken from the open set, the path is rebuilt by following `from` back to the start and reversing the list.
- Gizmos colour the board: yellow = in the open set, green = reached, red = unreachable (infinite distance).

The lab's closing hint: "Try playing with the settings, particularly HeightCostMultiplier. Does it ring a bell with NavMeshLink?" Both are edge costs. Raising the cost of an edge makes A* route around it, which is exactly what the link's Cost Modifier does.

Bonus slide: the "A\* Pathfinding Project" asset, with the advice "Don't implement everything on your own" and also "Don't always rely on assets".

### 16.2 Lab W12 — Unreal Animation and Simple AI ★

**Part I (26 slides)** prepares the player character and has no AI: import a rigged character (Mixamo is suggested for rigging and animations) as a skeletal mesh plus animations; make a **Blend Space** (`BlendSpace_Link_Movement`, axes HorSpeed and Speed) that blends idle, walk, run and strafe clips; make an **Animation Blueprint** (`ABP_Link`) whose EventGraph computes Speed and HorSpeed each frame and whose AnimGraph feeds them to the blend space; toggle walk and run with Left Shift.

**Part II (95 slides)** adds jumping, a sword and shield, and a slime enemy. The steps are built by prompting an AI coding agent that controls the editor, and each step is also given as manual steps. The recap slide lists what matters:

- "Animation: state machines, blend-by-bool, montages and slots, layered blend per bone."
- "Gameplay: sockets and attachment, overlap events and collision, world-space widgets."
- "AI: **Behavior Tree + Blackboard + decorators, AI Controller, NavMesh**."

Two parts of it belong to this lecture.

**(1) An FSM in practice: the jump state machine (slide 16).** "A state machine outputs one pose at a time and switches on rules."

```
              IsFalling                  NOT IsFalling
 (Entry) --> [Locomotion] ----------> [Fall Loop] ----------> [Land]
                  ^                                              |
                  +----------------------------------------------+
                      automatic near the end of the clip (blend 0.2 s)
```

Three states, three conditions on the edges: exactly "a node is a state and an edge is a condition" from lecture slide 15. ("No separate 'Jump' state: falling covers it.")

**(2) A behaviour tree in practice: the slime enemy (slides 51–76).**

| Unreal term | What it is in the lab |
|---|---|
| **Character** (parent class of `BP_Slimey`) | "you get a capsule, movement, and something an AI controller can possess" |
| **AI Controller** (`AIController_Slimey`) | The "brain" that possesses the pawn. On BeginPlay it calls **Run Behavior Tree**. "AI Controller runs the tree." |
| Auto Possess AI | Set to "Placed in World or Spawned" so every slime gets a controller |
| **Blackboard** (`BB_Slimey`) | "Blackboard = its memory". One bool key, `SeeingPlayer` |
| **Behavior Tree** (`BT_Slimey`) | "Behavior Tree = the AI's decision logic" |
| **Selector / Sequence** | "Selector: try children left to right; the first that succeeds runs. Sequence: run children in order." |
| **Task** (`BTTask_Roam`, `BTTask_PursuePlayer`) | A leaf action written as a Blueprint. It must end with **Finish Execute** (success or fail). "Wire On Fail too, or the tree stalls." |
| **Decorator** (Blackboard) | "Decorators gate branches": Roaming only if SeeingPlayer **Is Not Set**; PursuingPlayer only if it **Is Set** |
| **Observer Aborts** | "makes a decorator react while a branch runs. Without it, the slime finishes its roam and its 5 s wait before it notices you." Roaming = Self, PursuingPlayer = Lower Priority |
| **Pawn Sensing** | The perception component. On See Pawn → is it the player? → set `SeeingPlayer = true` |
| **Nav Mesh Bounds Volume** | The box inside which Unreal builds the NavMesh. "Press P to see the green walkable floor; no green means no movement." |
| AI Move To | Moves the pawn along the NavMesh to a point or an actor, with an acceptance radius |

The finished tree:

```
                             [ROOT]
                                |
                           [Selector]
                 ______________/ \________________
                /                                 \
   decorator: SeeingPlayer Is Not Set       decorator: SeeingPlayer Is Set
   (Observer Aborts: Self)                  (Observer Aborts: Lower Priority)
   [Sequence: Roaming]                      [Sequence: PursuingPlayer]
        /            \                                |
 [BTTask_Roam]   [Wait 5 ± 1 s]              [BTTask_PursuePlayer]
 random reachable point within 2500,         AI Move To the player, acceptance radius
 AI Move To it, Finish Execute               AttackRange = 100, then play the attack clip
```

Sense-Think-Act in this lab: **Sense** = Pawn Sensing writes to the Blackboard. **Think** = the Behavior Tree reads the Blackboard. **Act** = tasks call AI Move To on the NavMesh and play animations.

The rest of Part II is combat (the sword's overlap event calls the slime's `OnHit`, a world-space HP bar with Percent = Hp / OriHp, respawn at a random reachable point). The bonus slide names Unreal's more advanced **AI Perception System**.

---

## Part 17 — Movement techniques that are not on these slides (extra)

> **In plain words.** This extra part covers steering, which moves an agent smoothly toward a goal, and flocking, which makes groups like birds. Flocking uses three simple rules. It is not on the slides, but it can come up as an "explain and illustrate" question.
>
> **Words in this part.** *Steering behaviour* = a rule that pushes an agent's velocity. *Seek / Flee* = move toward or away from a point. *Arrive* = slow down when near the target. *Pursue / Evade* = seek or flee the future position of a mover. *Wander* = move in a random but smooth way. *Boid* = one bird-like agent in a flock. *Separation* = steer away from close neighbours. *Alignment* = steer toward the neighbours' average direction. *Cohesion* = steer toward the neighbours' average position. *Emerge* = appear from simple rules without a leader. *dt* = the time of one frame. *wS, wA, wC* = weights that set how strong each rule is. *|offset|²* = the squared length of an arrow.

Everything in this part is extra, beyond the slides. It is here because steering and flocking are standard game-AI topics and are easy to ask as "explain and illustrate". Learn flocking properly; skim the rest.

### 17.1 Steering behaviours

Pathfinding says *where* to go. Steering says how to move there smoothly, frame by frame. Each behaviour returns a steering force; the agent adds it to its velocity.

```
steering = desired velocity − current velocity
velocity = velocity + steering × dt      (limited to maxSpeed)
position = position + velocity × dt
```

| Behaviour | Desired velocity | Use |
|---|---|---|
| **Seek** | Toward the target at full speed: normalize(target − pos) × maxSpeed | Chase a fixed point |
| **Flee** | The opposite of seek: normalize(pos − target) × maxSpeed | Run away |
| **Arrive** | Seek, but slow down inside a radius: speed = maxSpeed × distance / slowRadius | Stop at a point without overshooting |
| **Pursue** | Seek the target's *future* position: target.pos + target.velocity × T | Intercept a moving target |
| **Evade** | Flee from that future position | Dodge a chaser |
| **Wander** | Seek a point on a small circle ahead of the agent that moves a little randomly each frame | Natural-looking roaming |
| **Obstacle avoidance** | Cast a ray (a "feeler") ahead; if it hits, push sideways away from the hit | Do not walk into things |

(The "Roam / Chase / Evade" states of the Pac-Man FSM on slide 15 are wander, seek and flee.)

### 17.2 Flocking (boids)

A flock of birds or a school of fish has no leader and no global plan. Each member ("boid") looks only at its near neighbours and follows three rules. Group behaviour emerges.

```
   SEPARATION                     ALIGNMENT                      COHESION

     o                             o->    o->                     o         o
       \                                                            \     /
        me ---->                   me ->                             (x) <------ me
       /                                                            /     \
     o                             o->    o->                     o         o

   Two neighbours are too         The neighbours all head        x = average position of
   close on the left, so          right, so me turns to          the neighbours, so me
   me steers away from them.      the same heading.              steers toward x.
```

| Rule | Looks at | Steers | Stops the flock from |
|---|---|---|---|
| **Separation** | Positions of very close neighbours | Away from them, stronger when closer | Colliding and overlapping |
| **Alignment** | Velocities of neighbours | Toward their average velocity | Moving in different directions |
| **Cohesion** | Positions of neighbours | Toward their average position (centre of mass) | Drifting apart |

```
function UpdateBoid(me, boids):
    neighbours = boids within radius R of me (not me)
    if neighbours is empty: return

    separation = (0, 0);  avgVel = (0, 0);  centre = (0, 0)
    for n in neighbours:
        offset = me.pos − n.pos
        separation += offset / |offset|²          // closer neighbour = bigger push
        avgVel     += n.vel
        centre     += n.pos
    avgVel /= count;  centre /= count

    alignment = avgVel − me.vel
    cohesion  = centre − me.pos

    accel   = wS × separation + wA × alignment + wC × cohesion
    me.vel  = limit(me.vel + accel × dt, maxSpeed)
    me.pos += me.vel × dt
```

**Worked example.** Me at (0, 0) with velocity (1, 0). Neighbour 1 at (2, 0) with velocity (0, 1). Neighbour 2 at (0, 2) with velocity (1, 1). Weights wS = 1.5, wA = 1, wC = 1, dt = 1.

```
Cohesion:    centre = ((2+0)/2, (0+2)/2) = (1, 1)            cohesion  = (1, 1) − (0, 0) = (1, 1)
Alignment:   avgVel = ((0+1)/2, (1+1)/2) = (0.5, 1)          alignment = (0.5, 1) − (1, 0) = (−0.5, 1)
Separation:  from n1: (0,0) − (2,0) = (−2, 0), |..|² = 4  →  (−0.5, 0)
             from n2: (0,0) − (0,2) = (0, −2), |..|² = 4  →  (0, −0.5)
             separation = (−0.5, −0.5)

accel   = 1.5 × (−0.5, −0.5) + 1 × (−0.5, 1) + 1 × (1, 1)
        = (−0.75, −0.75) + (−0.5, 1) + (1, 1) = (−0.25, 1.25)
new vel = (1, 0) + (−0.25, 1.25) = (0.75, 1.25)
```

The boid turns upward to go with its neighbours, while separation holds it slightly back from them.

| Strengths | Weaknesses |
|---|---|
| Three tiny rules give lifelike group motion | Each boid checks its neighbours: slow for huge flocks unless a spatial grid is used |
| No central controller; scales to any group shape | Hard to make the flock go to an exact place (add a "seek the goal" force) |
| Weights are easy to tune (tight school vs loose swarm) | Can jitter if the weights fight each other |

Games: bird flocks, fish schools, swarms and crowds; unit groups in strategy games combine flocking (to keep formation) with a flow field or A* (to know where to go).

---

## How this gets examined

No past paper has had a long question on this lecture. The nearest is the 2023-24 question on the fitness function of a genetic algorithm (question 10 below). The questions below are predictions, written in the style of the past papers: "run the algorithm and show the steps", "explain and illustrate", "write pseudo-code", "which technique would you use and why".

### Question 1 — Run A* on a grid and show the steps

*An agent at A must reach B on the grid below. `#` is a wall. A straight step costs 10 and a diagonal step costs 14. A diagonal step may not cut the corner of a wall. Use the Manhattan distance (10 per cell) as the heuristic. Show g, h and f for every cell you generate, the order in which cells are expanded, the final path and its cost.*

```
       col   1   2   3   4   5
     row 1   .   .   #   .   .
     row 2   A   .   #   .   B
     row 3   .   .   .   .   .
```

**Model answer.**

Definitions: g = cost from A along the best path found so far; h = 10 × (columns to B + rows to B); f = g + h. Always expand the open cell with the lowest f. On a tie, take the most recently added (the lecture's rule). Cells are (column, row). A = (1, 2), B = (5, 2), h(A) = 10 × 4 = 40.

| Step | Expand (lowest f) | Cells generated or re-checked: g, h, f, parent | Open list after the step (f) |
|---|---|---|---|
| 1 | A (g 0, f 40) | (2,2): 10, 30, **40**; (2,1): 14, 40, 54; (2,3): 14, 40, 54; (1,1): 10, 50, 60; (1,3): 10, 50, 60. Parent of all: A | (2,2) 40; (2,1) 54; (2,3) 54; (1,1) 60; (1,3) 60 |
| 2 | (2,2) (f 40) | Right and up-right are wall. Down-right to (3,3) would cut the corner of wall (3,2): not allowed. (2,1) and (2,3) through here would be g = 20, worse than 14. **Nothing changes** | (2,1) 54; (2,3) 54; (1,1) 60; (1,3) 60 |
| 3 | (2,3) (f 54, tie with (2,1)) | (3,3): g = 14 + 10 = 24, h = 30, f = **54**, parent (2,3) | (3,3) 54; (2,1) 54; (1,1) 60; (1,3) 60 |
| 4 | (3,3) (f 54, most recent) | (4,3): g = 34, h = 20, f = **54**, parent (3,3). Up-right to (4,2) would cut the corner of wall (3,2): not allowed | (4,3) 54; (2,1) 54; (1,1) 60; (1,3) 60 |
| 5 | (4,3) (f 54) | **B (5,2): g = 34 + 14 = 48, h = 0, f = 48**; (4,2): 44, 10, 54; (5,3): 44, 10, 54. Parent of all: (4,3) | B 48; (4,2) 54; (5,3) 54; (2,1) 54; (1,1) 60; (1,3) 60 |
| 6 | B (f 48) | B is the target: **stop** | – |

(In step 3, if (2,1) is taken first it generates nothing new, and (2,3) follows. The result is the same.)

Path, by following the parents back from B: B ← (4,3) ← (3,3) ← (2,3) ← A.

```
       col   1   2   3   4   5
     row 1   .   .   #   .   .
     row 2   A   .   #   .   B          A -> (2,3) -> (3,3) -> (4,3) -> B
     row 3   .   *   *   *   .          cost = 14 + 10 + 10 + 14 = 48
```

Final line: **the path is A → (2,3) → (3,3) → (4,3) → B with total cost 48; A\* expanded 6 cells** (Dijkstra on the same grid expands 11).

### Question 2 — FSM versus behaviour tree; design a guard

*(a) Compare a finite state machine with a behaviour tree. (b) A guard patrols between waypoints, chases the player when it sees them, and attacks when close. Design the guard's AI as an FSM and as a behaviour tree. Illustrate both. (c) Which would you choose, and why?*

**Model answer.**

(a) Comparison.

| | FSM | Behaviour tree |
|---|---|---|
| Structure | A graph: "a node is a state and an edge is a condition" | A tree: leaves are conditions (rules) and actions; inner nodes are sequences and selectors |
| How it runs | The agent is in one state; each tick it checks that state's outgoing conditions | The tree is ticked from the root; each node returns success or failure to its parent |
| Adding behaviour | A new state plus transitions to and from many states; the diagram gets cluttered | A new branch; nothing else is rewired |
| Reuse | Hard | Easy: a sub-tree is a reusable task |
| Priority | Hidden in the order the transitions are tested | Visible: left children are tried first |
| Best for | A few clear modes | Many layered behaviours |

(b) FSM design. States: Patrol (initial), Chase, Attack.

```
                        sees player                          distance <= attackRange
     +----------+ --------------------> +---------+ ------------------------> +----------+
 --> |  PATROL  |                       |  CHASE  |                           |  ATTACK  |
     +----------+ <-------------------- +---------+ <------------------------ +----------+
       ^      |     player not seen                    distance > attackRange
       +------+     for 5 seconds
     no player seen
```

| State | Action while in the state | Leaves the state when | Goes to |
|---|---|---|---|
| Patrol | Walk to the next waypoint | CanSee(player) | Chase |
| Chase | Run toward the player (NavMesh path) | distance ≤ attackRange | Attack |
| Chase | | player not seen for 5 s | Patrol |
| Attack | Play the attack, deal damage | distance > attackRange | Chase |

```
switch state:
    case Patrol:  MoveTo(waypoints[i]);  if reached: i = (i + 1) mod count
                  if CanSee(player): state = Chase
    case Chase:   MoveTo(player.position)
                  if Distance(player) <= attackRange:   state = Attack
                  else if timeSinceSeen > 5:            state = Patrol
    case Attack:  Attack(player)
                  if Distance(player) > attackRange:    state = Chase
```

Behaviour tree design. A selector tries the most important branch first.

```
                                [Root]
                                   |
                                  [?]  selector: first branch that succeeds
              _____________________|______________________
             /                     |                      \
           [->] attack            [->] chase              [Patrol]
           /      \               /      \                 action: walk to
 (In attack     [Attack     (Can see    [Move to           the next waypoint
   range?)       player]     player?)    player]
   rule          action       rule       action
```

Tick: (1) Attack sequence: if the player is in range, attack; the sequence succeeds and the selector stops. (2) Otherwise the first rule fails, so the selector tries the chase sequence: if the guard can see the player, move toward them. (3) Otherwise that fails too, and the selector runs Patrol.

(c) Choice. For exactly these three behaviours an FSM is enough: three states, four transitions, easy to debug. If the guard will grow (investigate a noise, call for help, take cover, flee at low health), I would use the behaviour tree: each new behaviour is one more branch under the selector, placed left or right according to its priority, and sub-trees such as "move to player" can be reused, while the FSM would need new arrows between almost every pair of states ("each feature with N values can require N times as many states").

### Question 3 — Flocking

*Explain how a flock of birds can be simulated. Illustrate the rules and give pseudo-code.*

**Model answer.** Each bird ("boid") is a simple agent with a position and a velocity. There is no leader. Every frame each boid looks at the neighbours within a radius and combines three steering rules:

```
   SEPARATION                     ALIGNMENT                      COHESION

     o                             o->    o->                     o         o
       \                                                            \     /
        me ---->                   me ->                             (x) <------ me
       /                                                            /     \
     o                             o->    o->                     o         o

   steer away from                steer to the average           steer toward the average
   neighbours that are            heading of the                 position x of the
   too close                      neighbours                     neighbours
```

1. **Separation**: steer away from neighbours that are too close, so boids do not collide.
2. **Alignment**: steer toward the average velocity (heading) of the neighbours, so the group moves the same way.
3. **Cohesion**: steer toward the average position of the neighbours, so the group stays together.

```
for each boid b:
    N = boids within radius R of b
    sep = sum over n in N of (b.pos − n.pos) / |b.pos − n.pos|²
    ali = average(n.vel for n in N) − b.vel
    coh = average(n.pos for n in N) − b.pos
    b.vel = limit(b.vel + (wS·sep + wA·ali + wC·coh) · dt, maxSpeed)
    b.pos = b.pos + b.vel · dt
```

The weights wS, wA, wC tune the look: a large wS gives a loose swarm, a large wC a tight ball. The flock-like motion is not programmed anywhere; it emerges from the three local rules. To make the flock go somewhere, add a fourth "seek the target" force. (A numeric example is in 17.2.)

### Question 4 — Can the enemy see the player?

*A guard stands at G = (4, 0, 2) and faces along f = (1, 0, 0). Its field of view is 120° and it can see 8 units far. The player is at P = (7, 0, 6). Explain, with a drawing and the calculation, how the game decides whether the guard sees the player.*

**Model answer.** Sight is modelled as a sight cone plus a line-of-sight check. Three tests, cheapest first.

```
        z
        ^            . P (7, 6)
        |          .
        |        .   d = P − G
        |      .
        |    .   angle θ between f and d
        |  G ------------> f = (1, 0, 0)          cone: 60° on each side of f, radius 8
        +----------------------------------> x
```

```
1. Range.   d = P − G = (7−4, 0−0, 6−2) = (3, 0, 4)
            |d| = √(3² + 0² + 4²) = 5            5 ≤ 8, in range.

2. Angle.   d̂ = d / |d| = (0.6, 0, 0.8)
            f · d̂ = 1×0.6 + 0×0 + 0×0.8 = 0.6    (= cos θ, because both are unit vectors)
            half-angle = 120° / 2 = 60°,  cos 60° = 0.5
            0.6 ≥ 0.5, so θ ≤ 60°: inside the cone.   (θ = cos⁻¹ 0.6 = 53.13°)

3. Line of sight.  Cast a ray from G in direction d̂ with length 5.
            If the first object the ray hits is the player: SEEN.
            If it hits a wall or crate first: NOT seen.
```

Final line: the player is in range (5 ≤ 8) and inside the cone (0.6 ≥ 0.5), so **the guard sees the player if and only if the ray cast reaches the player with nothing in between.**

The dot product is used because comparing f · d̂ with cos(half-angle) needs no inverse cosine, and its sign also tells front from back (a negative value means the target is behind the guard). Other variables such as scene brightness can shrink the range or the angle (slide 11).

### Question 5 — What is a NavMesh and how does an agent use it?

*Explain what a navigation mesh is and how an NPC uses it to walk to a destination. Illustrate.*

**Model answer.** A navigation mesh is "just a representation of walkable areas": the walkable floor of the level is covered with polygons, and "each segment of the mesh is always convex". Convex means any two points inside one polygon can be joined by a straight line that stays inside it, so inside a polygon the agent can walk straight without any search.

```
   +-----------------------------------+
   |  S            P1                  |        P1..P4 = convex walkable polygons
   |    \                              |        ##### = obstacle (not part of the mesh)
   +-----\----+-------------+----------+        S = start, E = end
   |      \   | ########### |          |
   |   P2  \  | ########### |    P3    |        The mesh as a graph:      (P1)
   |        \ | ########### |          |                                 /    \
   +---------\+-------------+----------+                              (P2)    (P3)
   |          \________  P4            |                                 \    /
   |                   \________ E     |                                  (P4)
   +-----------------------------------+

   A* on the graph gives the chain P1 -> P2 -> P4. After smoothing, the path is two straight
   segments from S, past the corner of the obstacle, to E.
```

Steps:

1. **Bake** the mesh from the level geometry before the game runs, for a given agent radius and step height (in Unity: NavMesh Surface → Bake; the blue area is walkable).
2. At run time, find the polygon containing the agent and the polygon containing the destination.
3. Treat the mesh as a **graph** (node = polygon centre, or polygon corners and edge midpoints; edge = shared side) and run **A\*** on it to get the chain of polygons.
4. **Smooth** the path by removing redundant points, so the agent walks in straight lines instead of zig-zagging from node to node.
5. The agent component (Unity's **NavMeshAgent**, called with `SetDestination(point)`) moves along the path each frame.

Extras that complete the system: a **NavMesh Link / OffMeshLink** joins separate pieces (jump across a gap); a **NavMeshObstacle** marks a moving object to avoid.

Why not a grid: one polygon replaces hundreds of cells, so there are far fewer nodes to search, and the mesh fits slopes, stairs and irregular rooms.

### Question 6 — Dijkstra versus A*

*(a) What is the difference between Dijkstra's algorithm and A\*? (b) Give an example where the heuristic makes A\* fail to find the shortest path.*

**Model answer.**

(a) Both keep a cost for every discovered node and repeatedly expand the cheapest one. Dijkstra expands the node with the smallest cost from the start, D(n). A* expands the node with the smallest F(n) = D(n) + H(n), where H(n) is a heuristic estimate of the cost from n to the target (for a 2D map, the Euclidean or Manhattan distance).

```
   Dijkstra: spreads in all directions          A*: stretched toward the target

          . . . . .                                    . .
        . . . . . . .                                . . . . . .
        . . S . . . .      T                         . S . . . . . T
        . . . . . . .                                . . . . . .
          . . . . .                                    . .
```

- "Dijkstra's algorithm is slower, but guarantees shortest path."
- "A* is faster, but only guarantees if the heuristic cost is always lower than the actual cost."
- With H = 0 for every node, A* is Dijkstra.

(b) Example. Graph with start S and goal G:

```
            1            3
     (S) ------- (A) ------- (G)            path S–A–G costs 4
       \                     /
        \ 2               1 /               path S–B–G costs 3   <- the shortest
         +------ (B) ------+

     heuristic:  h(A) = 1,   h(B) = 5,   h(G) = 0
     (the true cost from B to G is 1, so h(B) = 5 overestimates)
```

| Step | Expand | Open list after the step |
|---|---|---|
| 1 | S | A: f = 1 + 1 = 2;  B: f = 2 + 5 = 7 |
| 2 | A (f 2) | G: g = 1 + 3 = 4, f = 4;  B: 7 |
| 3 | G (f 4) | goal reached: stop |

A* returns S–A–G with cost 4, but the shortest path is S–B–G with cost 3. B was never expanded because its overestimated h made its f (7) look worse than the goal's (4). With an estimate that does not overestimate, for example h(B) = 1, f(B) = 3 < 4, B is expanded before G, G is updated to g = 3, and A* returns the shortest path.

Final line: **A\* is only guaranteed to be shortest when the heuristic never exceeds the true remaining cost.**

### Question 7 — Game AI versus "strong" AI

*AlphaGo can beat the best human players. Should a game studio put that kind of AI into its enemies? Should it drive its NPCs with an LLM?*

**Model answer.** No. "AI for games is not about developing a model that always win." The key point is "to develop solutions that can display intelligent-like behavior that can support gameplay". Three reasons:

1. **Fun**: an opponent that always wins or draws is frustrating. The designer wants the player to be challenged and then to win.
2. **Designability**: "the AI needs to be designable". A designer must be able to tune and predict behaviour (how fast the guard reacts, when it gives up). A trained network is hard to tune this way, which "may leave many machine learning models unsuitable".
3. **Cost**: "Using powerful AI, like LLM, also does not make sense in terms of cost." The lecture's example is an indie game whose demo cost over \$1,000 a day in LLM fees. Game AI must also run every frame for many agents on the player's machine.

So games use cheap, controllable techniques (FSM, behaviour tree, utility, A*) that only need to *look* intelligent.

### Question 8 — Case study: AI for a third-person cover shooter (slide 108)

*Look at the screenshot of a third-person cover-based shooter. Describe how you would build the enemy AI. Name specific techniques and where each is used.*

**Model answer**, organised as Sense-Think-Act.

| Layer | Technique | Where it is used |
|---|---|---|
| Sense | **Sight cone** (dot product test plus a ray cast) | An enemy notices the player only inside its field of view and when no cover blocks the line of sight |
| Sense | **Simplified hearing** (distance along the path through doorways) | Gunshots and footsteps alert enemies in nearby rooms |
| Think | **Behaviour tree with a blackboard** (or a hierarchical FSM: Combat / Search / Patrol) | Selector: retreat if low health → shoot from cover if the player is visible → move to cover → investigate the last known position → patrol |
| Think | **Utility scores** for cover points | Each cover spot is scored by distance, protection from the player's direction and a clear line of fire; the best score is chosen |
| Think | **Influence map** | Squad level: flank through cells with little player influence (the "sneak attack" of slide 103), avoid areas the player is aiming at |
| Act | **Navigation mesh + A\* + path smoothing** | Enemies run between cover points along natural, straight paths; NavMesh links let them vault over low walls |
| Tuning | Reaction delays, limited accuracy | Keeps the fight fair: the aim is intelligent-*looking* behaviour that supports gameplay, not an enemy that always wins |

I would not use reinforcement learning or an LLM for these enemies: the result would be hard to design and costly (slides 4 and 8).

### Question 9 — Strategic AI in a real-time strategy game

*(a) How can an RTS AI decide where to build a defence tower and where to send its soldiers? Give the formulas. (b) Five thousand enemy units must all walk to the player's base. Which pathfinding technique would you use and why?*

**Model answer.**

(a) With **influence maps**. Each object "extrudes influence" onto the grid around it, fading with distance; my objects are positive, enemy objects negative. Summing per cell gives My Influence I₊ and Opponent Influence I₋, and from them:

```
Influence map       I_Δ = I₊ − I₋        who controls the cell
Tension map         T   = I₊ + I₋        how much force from both sides is there
Vulnerability map       = T − I_Δ        tension that I do not control

Example cell with I₊ = 5, I₋ = 3:   I_Δ = 2,   T = 8,   vulnerability = 8 − 2 = 6
```

Decisions (slide 102): build defensive buildings where my vulnerability is **highest**; place vulnerable objects where it is **lowest**; send soldiers to where tension is **highest**; expand where tension is **lowest** and I have a slight influence advantage.

(b) A **flow field**. Running A* 5,000 times is too slow, and all units share one target. Flood fill once outward from the base (a Dijkstra variant that "expands from the target") so every cell holds its distance to the base; store in each cell the direction to its lowest-valued neighbour. Each unit only reads the arrow in its own cell. The cost is one fill per target, not one search per unit.

### Question 10 — Fitness function (asked in 2023-24)

*An avatar is trained by a genetic algorithm to complete an obstacle level (as in slide 106). Suggest a fitness function.*

**Model answer.** The fitness function gives each candidate controller one number saying how well it did; the best-scoring candidates are kept and mutated for the next generation. For this level:

```
fitness = distance travelled toward the goal
        + large bonus if the goal is reached
        − small penalty × time taken
        − penalty for each fall
```

Distance gives a signal even to early generations that never finish (generation 1 just falls over). The bonus makes finishing the top priority. The time penalty prefers faster runs. The function must reward what the designer really wants, because the algorithm will exploit any loophole in it.

---

## Common mistakes

1. **Saying game AI should be as strong as possible.** The slide answer is the opposite: intelligent-*like* behaviour that supports gameplay, and designable.
2. **Mixing up selector and sequence.** Sequence (→) needs *all* children to succeed and stops at the first failure. Selector (?) needs *one* child to succeed and stops at the first success.
3. **Mixing up decision tree and behaviour tree.** A decision tree asks about attributes and its leaves are the chosen state or action. A behaviour tree orders the execution of tasks.
4. **Drawing an FSM without conditions on the arrows, or without marking the initial state.** "A node is a state and an edge is a condition."
5. **Forgetting that rule order is priority** in rule-based AI. Swapping two lines changes the behaviour.
6. **Stopping Dijkstra or A\* when the target is first discovered.** Stop when the target is the *current* (cheapest) node. A cheaper route to it may still appear (node 9 in 8.2 went from 10 to 6).
7. **Forgetting to update a cell that is reached again more cheaply**, and forgetting to change its parent at the same time.
8. **Adding h into g.** g is only the real cost so far. h is used only inside f and is never accumulated along the path.
9. **Computing h around the obstacles.** The heuristic ignores walls: Manhattan = 10 × (dx + dy) straight to the target.
10. **Using 10 for a diagonal step.** Straight = 10, diagonal = 14. And no diagonal past the corner of a blocked cell.
11. **Claiming A\* always finds the shortest path.** Only if the heuristic never overestimates. Dijkstra always does.
12. **Calling NavMesh and A\* alternatives.** The NavMesh is the map representation (a graph of convex polygons). A* is the search that runs on it.
13. **Saying NavMesh polygons can be any shape.** They are convex, and that is why walking straight inside one is always safe.
14. **Comparing the dot product with the angle.** Compare f · d̂ with **cos(half-angle)**, using the *half* field of view, and normalise d first. Then still do the ray cast: inside the cone does not mean visible.
15. **Running a flow field from each unit.** The flood fill starts at the **target** and is shared by every unit.
16. **Swapping the influence formulas.** Influence = mine − theirs. Tension = mine + theirs. Vulnerability = tension − influence.
17. **Describing GOAP as a hand-made tree.** In GOAP the developer lists goals and actions (with preconditions and effects); the planner finds the sequence with A*.

---

## Check yourself

1. (MCQ) According to the lecture, the key point of AI in games is to: (a) always beat the player; (b) use the newest deep model; (c) display intelligent-like behaviour that supports gameplay; (d) minimise memory use.
2. (MCQ) In rule-based AI the order of the if-statements indicates: (a) execution speed; (b) priorities; (c) the number of states; (d) nothing.
3. (Short) In an FSM, what does a node represent and what does an edge represent?
4. (MCQ) Which behaviour tree node returns success as soon as one child succeeds? (a) sequence; (b) selector; (c) action; (d) root.
5. (Trace) A tree is Sequence[ Selector[ rule P, action X ], rule Q, action Y ]. P fails, X succeeds, Q fails. Which leaves are run, and what does the root sequence return?
6. (Calculation) An NPC has three possible tasks with utility scores 6, 3 and 1. If the score is used as a probability, what is the chance that it picks the first task?
7. (Calculation) A cell is 4 columns and 3 rows from the target. Cell size 10. Give the Manhattan and the Euclidean heuristic.
8. (Calculation) A cell is reached by a diagonal step from a parent whose g is 24. The cell is 2 columns and 1 row from the target. Using the lecture's costs and the Manhattan heuristic, find g, h and f.
9. (MCQ) A* is guaranteed to return the shortest path when: (a) the grid is square; (b) the heuristic never overestimates the real remaining cost; (c) diagonal steps are forbidden; (d) ties are broken by the most recently added node.
10. (Short) What does A* become if H(n) = 0 for every node?
11. (Calculation) Graph: S–A = 4, S–B = 1, B–A = 2, A–T = 1, B–T = 5. Run Dijkstra from S to T. Give the order in which nodes become the current node, the shortest path and its cost.
12. (Short) Why must every polygon of a navigation mesh be convex?
13. (Short) In Unity, which component do you use for (i) a crate that slides across the corridor, (ii) letting an agent jump a gap between two platforms, (iii) the character that walks?
14. (Calculation) In a cell, my influence is 5 and the opponent's is 3. Give the influence, tension and vulnerability values with the slide formulas.
15. (MCQ) Five thousand zombies all walk to the player's base. The best technique is: (a) one A* search per zombie; (b) depth-first search; (c) a flow field; (d) a decision tree.
16. (Short) In GOAP's "thinking graph", what is a node, what is an edge, and which algorithm picks the action sequence?
17. (Calculation) A guard at the origin faces f = (0, 0, 1). Field of view 60°, view distance 10. The player is at (3, 0, 4) with nothing in between. Is the player seen?
18. (Short) After A* on a NavMesh the path zig-zags through edge midpoints. What is the fix called and what does it do?
19. (Short) Give two reasons from the lecture why driving NPCs with an LLM may be a bad idea.
20. (Short) In a flow field a unit stands on a cell with value 3. Its four neighbours hold 4, 2, a wall and 4. Which way does it step, and why?

### Answers

1. **(c)**. Slide 4, almost word for word. "Always win" is explicitly rejected.
2. **(b)**. "The order of the statements indicates priorities" (slide 14).
3. A node is a **state** (what the agent is doing); an edge is a **condition** that moves it to another state (slide 15).
4. **(b)** selector (fallback): "select the first successful node". A sequence needs all children.
5. P runs and fails; X runs and succeeds, so the selector succeeds. The sequence moves on: Q runs and fails, so the **sequence fails**. Y is never run. Leaves run: P, X, Q.
6. 6 / (6 + 3 + 1) = 6/10 = **0.6** (60%).
7. Manhattan = 10 × (4 + 3) = **70**. Euclidean = 10 × √(4² + 3²) = 10 × 5 = **50**.
8. g = 24 + 14 = **38**; h = 10 × (2 + 1) = **30**; f = 38 + 30 = **68**.
9. **(b)**. Slide 76: "only guarantees if the heuristic cost is always lower than the actual cost".
10. **Dijkstra's algorithm**: with no heuristic it expands by cost so far only.
11. Start: D(S) = 0. Current S: A = 4, B = 1. Current B (1): A = 1 + 2 = 3 (cheaper than 4, update), T = 1 + 5 = 6. Current A (3): T = 3 + 1 = 4 (cheaper than 6, update). Current T (4): stop. Order: **S, B, A, T**. Path **S → B → A → T**, cost **4**.
12. Inside a convex polygon any two points can be joined by a straight line that stays inside, so the agent can walk straight anywhere within one polygon without leaving the walkable area. Search is only needed between polygons.
13. (i) **NavMeshObstacle**; (ii) **NavMesh Link** (OffMeshLink); (iii) **NavMeshAgent**.
14. Influence = 5 − 3 = **2**. Tension = 5 + 3 = **8**. Vulnerability = 8 − 2 = **6**.
15. **(c)**. One flood fill from the target serves every unit.
16. Node = a **world state**; edge = an **action**; cost can be the number of actions; **A\*** selects the sequence, with the planner building the graph backward from the goal.
17. d = (3, 0, 4), |d| = 5 ≤ 10, in range. d̂ = (0.6, 0, 0.8). f · d̂ = 0.8. Half-angle = 30°, cos 30° = 0.866. 0.8 < 0.866, so the angle (36.87°) is larger than 30°: outside the cone. **Not seen**, and no ray cast is needed.
18. **Path smoothing**: gradually remove redundant points. If the agent can go straight from one path point to a later one without leaving the walkable area, the points in between are deleted.
19. Any two of: it is costly (over \$1,000 a day in the lecture's example); it is not designable or predictable; game AI does not need to be that powerful, it only needs to look intelligent and support gameplay.
20. Toward the neighbour with value **2**. The numbers are distances to the target, so stepping to the lowest neighbour is the shortest way there.


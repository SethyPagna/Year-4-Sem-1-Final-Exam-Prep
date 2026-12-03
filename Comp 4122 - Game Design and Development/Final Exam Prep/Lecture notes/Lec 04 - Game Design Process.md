# Lec 04 — Game Design Process

> **Built from:** all 103 slides of "Lecture 4 - Game Design Process.pdf" (text and pictures), plus the 59 pages of "Lab W5 - Unreal Level Prototyping.pdf".
> **Exam weight:** high. MDA has been asked directly ("explain the MDA framework in your own words", 5 marks; "what is MDA and how does it help", 1 mark; "use MDA to judge a puzzle element in a horror chase game", 5 marks), and the 2025-26 paper had a 10-mark game design analysis question. The many small lists (player types, GDD styles, seven problem-solving methods) are natural MCQ material.

---

## Easy lesson — read this first

> **How to use this note.** Read this easy lesson first (about 20 to 30 minutes). It explains the whole lecture in simple words. Then read the detailed Parts below it. If a word is new, look it up in `0b - Glossary.md`. If the maths is new, read `0a - Basics From Zero.md` first.

### 1. The big picture

This lecture asks one question: how do you design a game that people enjoy? There is no formula for this. Making a game is a creative job, so designers look at a game from many viewpoints. Each viewpoint is called a **lens**. The lecture gives you about ten lenses: why people play, what people need, who the players are, what makes a game different from a film, how to write the design down, and how to fix problems.

Think of a doctor. A doctor checks your heart, your blood and your weight. Each test shows a different part of your health. A game designer does the same with a game idea. Each lens shows a different part of the design.

The most important lens is **MDA**. It says: the designer builds rules, the rules create behaviour, and the behaviour creates feelings. The exam asks you to explain this and to use it on a game in a picture.

### 2. What you need before you start

- No maths is needed for this lecture.
- You need a few game words: player, level, rule, prototype. They are explained below when they first appear. If you want more, read `0a - Basics From Zero.md`, section 1 (Game words).
- The lab part at the end uses Unreal Engine words such as Actor and Pawn. Section 1 of the primer helps with "engine", "scene" and "object".

### 3. The ideas, one at a time

**Idea 1: There is no single recipe, so we use "lenses"**

If a recipe made a perfect game, every game would be the same, and nothing would be new. So a designer looks at a design from several sides. Each side is a lens. In an exam answer, say the lens first: "Using the MDA framework, ...".

The official word is **lens**. It means one viewpoint for judging a design.

In the exam: you rarely get a question about this alone. You use it as the opening sentence of an analysis.
Full detail: Part 1 below.

**Idea 2: Why we play: fun is practice for survival (Natural Funativity)**

"Make the game fun" is a goal, not a method. To find a method, ask why humans enjoy things. The theory says: we enjoy what once kept our ancestors alive. A kitten that chases a ball practises hunting with no danger. A game is the same: safe practice with rewards.

The official word is **Natural Funativity Theory**. It says "all fun derives from practising survival and social skills". It names three kinds of fun. Remember **Body, Brain, Buddies**.

- **Physical fun** trains the body: moving, aiming, timing, using tools. The slides also put exploring a place here.
- **Mental fun** trains the brain: spotting and making patterns, planning, sorting what you collected.
- **Social fun** trains life in a group: stories, chat, showing off, teamwork. The slides put storytelling here.
- **Multipurpose fun** means one activity mixes all three. Such games tend to be popular.

Tiny example: a team hunt in Monster Hunter. The party list is social. The attack hitting the monster is physical. Choosing and wearing armour sets is mental and social.

In the exam: "Why is this game fun?" Name which of the three kinds the game gives, and point to a feature.
Full detail: Part 2 below.

**Idea 3: Games meet human needs (Maslow)**

Everyone has needs, such as food, friends and respect. A game is a safe place where a need can be met. Maslow put needs in a pyramid of five layers. Bottom to top: Physiological, Safety, Belonging-Love, Self-Esteem, Self-Actualization. A memory sentence: "Please Save Before Every Attempt".

The official word is **Maslow's hierarchy of needs**. The slides call the bottom two layers "basic needs", the next two "psychological needs", and the top one "self-fulfillment". Keywords: food and shelter; security; friends and family; achievement and respect; creativity.

Tiny example: the slide suggests an MMORPG (online role-playing game with very many players) serves Belonging-Love, a strategy game Self-Esteem, and a sandbox game (build and play freely) Self-Actualization.

In the exam: "What needs does this game fulfil?" Name one or two layers and say what in the picture serves them.
Full detail: Part 3 below.

**Idea 4: Know who the game is for (audience)**

A game is made for a **target audience**: the group of people you expect to buy it. A small group of **heavy users** often brings most of the money. The slide gives two ways to say this. In the "square root" version, a group of N people has about the square root of N people who give half the result. For 10,000 players, the square root is 100, so 100 players give half the result. In the "80/20 rule", 20% of users give 80% of the sales.

The official words are **hardcore gamer** (a heavy player) and **casual gamer** (all other gamers). Hardcore players play long sessions, accept frustration, and want to modify games. Casual players play short sessions and want simple controls.

Tiny example: Ghost of Tsushima is named on the slide for its higher threshold for frustration, which hardcore players accept.

In the exam: "What type of player would enjoy this game?" Also a small calculation of the square-root or 80/20 kind.
Full detail: Part 4 below.

**Idea 5: Types of player (Bartle and Fullerton)**

Players want different things. Bartle sorted them into four types using two questions. First: does the player care about other **players** or about the game **world**? Second: does the player want to **act on** things or **interact with** them?

The official word is **Bartle's player types**.

- **Killer** acts on players: wants to win and defeat others (the slide shows under 1%).
- **Achiever** acts on the world: wants points, levels, badges (about 10%).
- **Socializer** interacts with players: wants to play with people (about 80%).
- **Explorer** interacts with the world: wants to discover new areas (about 10%).

Memory order, clockwise from top left: K-A-E-S.

Fullerton has ten types and says the list is "not exhaustive": Competitor, Explorer, Collector, Achiever, Joker, Artist, Director, Storyteller, Performer, Craftsman. The last five are about what you make or show.

Tiny example: a racing game with a "1st" rank and rival list suits the Killer (Bartle) or Competitor (Fullerton).

In the exam: "What type of player is this?" Name the type, then point to the feature in the picture that proves it.
Full detail: Part 4 below.

**Idea 6: Escapism, and a game is HCI**

Some people say games are "escapism": leaving everyday life. The lecture says this is not bad. Different games give a channel to meet different needs (Idea 3).

The official word is **HCI**, short for human-computer interaction. The lecture says game development is hard because you must care about technology and psychology at the same time. What you build (rules, graphics, sound) is technology. What happens in the player's head (emotion, attention, memory) is psychology. Play happens where the two meet.

In the exam: usually a short MCQ (multiple-choice question) or a supporting point. The link to remember: mechanics are on the technology side, dynamics are in the overlap.
Full detail: Part 5 below.

**Idea 7: What makes a game a game: agency, rules, feedback**

A film is **linear**: events come in one fixed order, and you only watch. A game has **agency**: you make choices that change what happens. On a chess board, every position the rules allow forms the **possibility space**.

But agency alone is not enough.

- **Rules** give a **value structure**. Without rules, no move is better than another. Then a choice means nothing. Rules say checkmate is good and losing your queen is bad.
- **Feedback** tells you how you are doing. The slides use MS Paint as the bad example. It has huge agency, but almost no picture you draw earns any reward. So it is a tool, not a game.
- Feedback must come at several time scales. Short-term: "I can move the character". Mid-term: "My character survives". Long-term: "I beat the boss". 

The official words are **agency**, **possibility space**, **value structure** and **feedback**.

In the exam: "How is a game different from a film?" or "Why is MS Paint not a game?" Use agency, rules and feedback as a checklist.
Full detail: Part 6 below.

**Idea 8: Searching for new designs (game space and references)**

Each game has its own possibility space. Put all of them together and you get the **game space**. Some regions are fun and already taken (chess, checkers). Other fun regions nobody has found yet. The designer's job is to search for a new fun region. A safe way to start is "Game Design 101": look at game references, which are known games, and explore near them.

A new region can also be found by accident: Maxis planned a helicopter game, but the city tool was more fun, so they made SimCity.

The official words are **game space** and **game references**.

In the exam: a short explanation, or an example of "unintended exploration".
Full detail: Part 7 below.

**Idea 9: Prototypes: test, do not guess**

Nobody can imagine exactly how a game will feel. So a designer builds a rough version and plays it. A rough version built to test an idea is a **prototype**. The decision loop is: build small, play, decide, repeat. The slide calls this rapid prototyping.

There are two splits.

- **Throwaway** prototype: test, then throw it away. The slides say it is useful for gameplay.
- **Evolutionary** prototype: keep building on it until it is the product. The slides say it is useful for technical work.
- **Physical** prototype (paper, cards, tokens): fast, and it helps you focus on the game mechanic.
- **Digital** prototype: runs on a computer. It is closer to the final product but takes longer.

In the exam: "Throwaway is useful for what?" The answer is gameplay. Do not reverse the two.
Full detail: Part 8 below.

**Idea 10: Verbs: list what the player can do**

A **verb** is one action the player can take. Listing the verbs is the shortest way to describe a game. Checkers has three: move a checker forward, jump an opponent's checker, move a checker backwards (kings only). Few verbs make a game easy to learn. Many verbs make it rich but harder to learn.

A verb can have several actions. In Mario, jump is one verb, but a long press gives a high jump. Verbs can also mix: dash plus jump gives a higher jump, and jump plus a wall gives a wall jump. A beginner still only needs "move" and "jump".

The official word is **verb**. The slides say verbs "constitute operative action".

In the exam: "List the verbs of this game", or "How can few verbs still give depth?"
Full detail: Part 8 below.

**Idea 11: Writing the design down (GDD)**

A team must build the same game. So they write the decisions down in a **Game Design Document**, or **GDD**. There is no standard form. The slides show three styles and one helper.

- **Concept art** is early drawing. It shows the direction of the game before 3D work starts.
- **Design bible**: one huge text document, 100 or more pages, built on a template. Pro: one definitive place for everything. Cons: does not scale up, hard to update, hard to search, and people do not read it.
- **Design wiki**: a website of small linked pages. Pros: easy to reach, easy to update, team edits it, and it tracks history. Cons: needs constant care, and it hides design relationships.
- **One-page design**: the whole design as one labelled picture. It was proposed by Stone Librande. Pros: forces a complete and short design, and highlights relationships. Cons: cannot hold every detail, and has no fixed structure.

The lecturer's advice: mix and match, and build a documentation style that works for you.

In the exam: "Compare the design bible, wiki and one-page design." Remember: the wiki hides relationships, the one-page design highlights them.
Full detail: Part 9 below.

**Idea 12: MDA, the main framework: rules, behaviour, feelings**

A game is a product, but its use is unpredictable. A film is the same for everyone. A game is different for each player. So the designer cannot write the experience directly. MDA gives a chain of three layers.

The official word is **MDA**, short for Mechanics, Dynamics, Aesthetics.

- **Mechanics** are the rules, numbers and actions the designer builds. The slide says "data representation and algorithm". Test: could you find it in the code or the rulebook?
- **Dynamics** are the behaviour at run time, when the mechanics react to the player and to each other. Test: does it appear only when someone plays?
- **Aesthetics** are the emotional responses the game aims to give the player. Test: is it a feeling? **It does not mean graphics.**

Mechanics cause dynamics. Dynamics cause aesthetics. The designer can only change mechanics directly. The player feels the aesthetics first.

The paper names eight aesthetics: Sensation (sense-pleasure), Fantasy (make-believe), Narrative (drama), Challenge (obstacle course), Fellowship (social framework), Discovery (uncharted territory), Expression (self-discovery), Submission (pastime).

The key design habit is to **backpropagate the design**. That means to design backwards. Step 1: define the feeling. Step 2: predict the behaviour that gives this feeling. Step 3: design the rules that give that behaviour. Then playtest (let real people play it) to check the chain.

Tiny example: you want Fellowship (aesthetic). You want players to stay close and help each other (dynamic). So a downed player can only be revived by a teammate next to them (mechanic) *(extra)*.

In the exam: "Explain MDA in your own words" (5 marks), or "What is MDA and how does it help?" (1 mark). Give the three layers, the chain, the diagram, and the "decide aesthetics first" point.
Full detail: Part 10 below.

**Idea 13: MDA in action: Zelda's breaking weapon and Flower**

Zelda: Breath of the Wild. Mechanic: weapons break (they have limited durability, a number that counts down). Dynamic: your weapon may break in the middle of a fight. Aesthetic: shock and a feeling of challenge.

Flower is a game where you control the wind and carry petals over hills. The team chose the aesthetic first: calm and relax. Then they tested each idea against it. Time limits, scores, resources, levels and spells are "fun" in general, but they create rushing, worry and grinding, which is stress. That is the opposite of calm, so they were cut. Only "control the wind" stayed. The designer said fun does not always help the emotion you want to deliver.

The lesson: a feature is not good or bad by itself. It is good if its dynamics serve the target aesthetic, and bad if they work against it.

In the exam: "Is feature X good or bad for game Y? Use MDA." Say the target aesthetic first, then trace the feature through M, D, A, then give a verdict.
Full detail: Part 10 below.

**Idea 14: Seven ways to solve a design problem**

Game design is decision making, so you must solve problems. The lecture gives seven methods, each with one game. A memory sentence: "Quickly Identify, Double, Flip, go Elsewhere, hit Many, Study".

1. **Quick iterations** (Diablo). Try a fix, test it, discard it if it fails. Four tries ended with health globes (items that heal you) dropped by enemies.
2. **Identify the constraints** (Halo 3). List what must stay, then change something else. The sniper kept range, damage, accuracy and insta-kill headshots (a head shot that kills at once). The time between shots went from 0.5 to 0.7 seconds.
3. **Double or cut in half** (Civilization). Make a big change so you see the effect. The map was cut in half. This is Sid Meier's advice.
4. **Flipping the design** (Shovel Knight). Turn a cost into a reward. Skipping a checkpoint (a place where progress is saved) was made to give gold.
5. **Solve the problem elsewhere** (The Last of Us). Players missed the upgrade menu (the UI, the on-screen menus), so upgrades moved to a workbench in the world.
6. **Solving multiple problems at once** (New Super Mario Bros. Wii). A dead player becomes a bubble that others rescue. This fixes waiting and different skill levels together.
7. **Study player behaviors** (Gears of War). Pros reload early, novices empty the clip. So the last few bullets do extra damage.

Tiny example: a boss with 1,000 HP feels slightly long. Test 500, not 950 *(extra)*. (HP = hit points, how much damage a character can take.)

In the exam: "The design has problem P. How would you fix it?" Name one method and its game.
Full detail: Part 11 below.

**Idea 15: Guiding a player without forcing (Zelda open world)**

This case study uses many earlier ideas. The target aesthetic is freedom, discovery and curiosity, while making progress. Freedom and progress pull against each other.

- Problem 1: too open. No progress. This is the MS Paint problem (agency with no feedback).
- First fix: landmark towers. But the lure (something that pulls the player) was "super effective". Players walked tower to tower in lines and the world felt linear.
- Second fix: many more, smaller landmarks (shrines, stables, enemy camps, giant enemies), each with a different short-term reward. The player chooses which matters now (agency and feedback). The heat map (a map showing where players walked) spread over the whole map.
- The **triangle rule**: triangle hills hide what is behind them, so the player is not overwhelmed. Walking around a hill reveals something new.
- Powerful enemies scare the player away. Rain makes climbing hard, so the player picks other routes.

Three kinds of soft guidance: **pull** (landmarks), **hide and reveal** (triangle rule), **push** (powerful enemies, weather). None is a wall.

In the exam: "How do you guide a player in an open world without forcing them?" Name the three kinds of guidance with an example of each.
Full detail: Part 12 below.

**Idea 16: Level prototyping in Unreal (the lab)**

The lab applies "prototype first" to levels. Build the level from plain boxes first, then real models, then lights, then final polish. The four passes are: Prototype Pass, Meshing Pass, Lighting Pass, Polish Pass. Boxes take minutes to change. Finished art takes days. The industry calls the box version a **blockout** or **greybox** *(extra, not in the lab file)*.

Unreal words from the lab: an **Actor** is anything placed in a level. A **Pawn** is an Actor that a player or AI can control. A **GameMode** holds the rules of the level, such as which Pawn the player starts as.

In the exam: usually "What is level prototyping, and why?" or a short MCQ.
Full detail: Part 14 below.

**Smaller topics you should recognise**

- **Part 13, references.** A list of books and talks. The book *The Art of Game Design: A Book of Lenses* is the source of the word "lenses". Fullerton's book is the source of the ten player types. Low priority.
- **Hardcore four experiences.** Internal, hard fun, easy fun, social.
- **Lab sublevels and lighting.** A slow squeeze through a gap hides loading of the next area.
- **Common mistakes list.** Read it at the end. It lists 17 traps.

### 4. How to answer the exam questions, step by step

**Type 1: "Explain the MDA framework in your own words" (about 5 marks)**

Sentence frame: say what MDA stands for; why a game's use is unpredictable; one line per layer; the designer changes mechanics but the player feels aesthetics first; decide aesthetics first; one example.

Model answer in simple words:

MDA stands for Mechanics, Dynamics and Aesthetics. It is a framework to analyse and design games. A game is made by a designer and used by a player, but its use is unpredictable, because two players do different things. So MDA breaks a game into three layers, and each causes the next.

Mechanics are what the designer builds: rules, numbers and actions. Dynamics are the behaviour that appears when people play. Aesthetics are the feelings the game aims to give, such as challenge or discovery. Aesthetics does not mean graphics.

The designer can only change the mechanics directly, but the player feels the aesthetics first. So the designer decides the target feeling first, predicts the behaviour that gives it, and then builds the rules. Example: in Zelda: Breath of the Wild, weapons have durability (mechanic). So a weapon may break in a fight (dynamic). This gives shock and challenge (aesthetic).

Draw the three boxes with arrows too, and a backwards arrow marked "decide aesthetics first".

**Type 2: "Is feature X good or bad for game Y? Use MDA" (about 5 marks)**

Sentence frame: "The target aesthetic is ... The feature is the mechanic ... It creates the dynamic ... This gives the feeling ... That matches or fights the target, so it is good or bad. A better version is ..."

Model answer: a horror game has monsters that always chase you, plus a search-and-combine puzzle. The target aesthetic is fear and tension. A good case: searching keeps the player in a dangerous room, so tension rises. A bad case: combining objects needs calm thinking, but the monster never allows it, so frustration replaces fear. Verdict: more likely bad as described. Fix: make the puzzle short, in real time, so the dynamic becomes "solve under threat".

**Type 3: "Analyse this game design" (picture or description, about 10 marks)**

Use seven steps in order. Memory: **Who, Why, Aim, Mechanics, Dynamics, Check, Fix**. Write one or two sentences for each, and point to something you can see in the picture.

1. Who: genre and audience. "This is a ... game for ... players. It mainly serves the ... type because ..."
2. Why: need and fun. "It fulfils the need for ... and gives ... fun through ..."
3. Aim: two or three of the eight aesthetics.
4. Mechanics: verbs and key rules. "The player can ... The key rule is ..."
5. Dynamics: "Because of this, players tend to ..."
6. Check: agency, value structure, feedback at each time scale (seconds, minutes, hours).
7. Judge and fix: one strength, one weakness, one fix that names a method.

Rough marks split for 10 marks: steps 1 to 3 about 3 marks, steps 4 to 6 about 5 marks, step 7 about 2 marks. If the question says "use MDA", spend most of the answer on steps 3 to 5 and 7.

Be specific. "The game has good mechanics" earns nothing. "The safe zone shrinks every few minutes, which forces hidden players to move" earns marks.

Example: for a battle royale with a shrinking zone, the note's Practice analysis 1 gives a full model. Its core is: the zone makes hiding unsafe (dynamic), tension builds to a crowded final circle (aesthetic), and one mechanic fixes several problems at once.

**Type 4: Short "explain" or list questions**

- Player types: name the type, then the proof in the picture.
- Compare documentation styles: say the wiki hides relationships and the one-page design highlights them.
- Fix a problem: name one of the seven methods and its game.

**Type 5: The small calculation (square root and 80/20)**

Steps: write N, the number of players. Square-root version: take the square root of N; that many players give 50% of the result. 80/20 version: take 20% of N; they give 80% of the sales.

Worked example (from the note): N = 10,000. The square root is 100, so 100 players give half the result. Practice: N = 40,000. The square root is 200. 20% of 40,000 is 8,000.

### 5. Quick check

1. In MDA, "the weapon may break during a fight" is a mechanic, a dynamic or an aesthetic?
Answer: A dynamic. It happens at run time when the rule meets a fight. The rule "weapons break" is the mechanic.

2. What should a designer decide first, according to "backpropagate the design"?
Answer: The aesthetics, which means the feeling.

3. Name Bartle's four player types and say which one acts on the world.
Answer: Killer, Achiever, Socializer, Explorer. The Achiever acts on the world.

4. Why is MS Paint not a fun game, according to the slides?
Answer: It has huge agency but lacks feedback. Only tiny parts of the possibility space give a reward.

5. Which kind of prototype is useful for gameplay: throwaway or evolutionary?
Answer: Throwaway. Evolutionary is useful for technical work.

6. Name the three kinds of fun in Natural Funativity Theory.
Answer: Physical, mental and social.

### 6. Where to go next

1. Read the Parts marked with a star first: Part 10 (MDA, the most examined), then Part 11 (seven methods), Part 12 (Zelda open world), then Part 2.3, 4.3, 6.2, 6.3 and 9.7.
2. Read "How this gets examined" in this note. Learn the seven-step template (Who, Why, Aim, Mechanics, Dynamics, Check, Fix). Then try the three practice analyses without looking at the answers.
3. Do the section "Lecture 4 — Game Design Process" in `6 - MC Question Bank.md`.
4. Do the design-analysis questions in `3 - Mock Exam A.md` and `4 - Mock Exam B.md`.
5. Read the worked past-paper design questions in `2 - Past Papers Worked Solutions.md`. Compare each with the model answers for past questions A, B and C in this note.
6. Finish with "Common mistakes" and "Check yourself" at the end.

---

## The lecture in one minute

- There is **no unified theory** of game design. It is a creative process, so we look at a design through several **lenses** (viewpoints). Every model below is one lens.
- **Why we play:** fun comes from practising survival and social skills in a safe place (**Natural Funativity Theory**). Three overlapping kinds of fun: **physical, mental, social**.
- **Games fulfil human needs** (Maslow's pyramid) for a **target audience** (hardcore or casual; Bartle's 4 player types; Fullerton's 10 player types).
- **A game differs from a book or film because it has agency:** the player explores a **possibility space**. Agency alone is not enough. A game also needs **rules** (a value structure) and **feedback** (short, mid and long term).
- **A designer searches the game space** for a new region that is fun, starting from **game references**, and decides things by testing **prototypes**, because nobody has perfect imagination.
- **Specifying a game:** list the **verbs** (what the player can do), and communicate with a **Game Design Document**: design bible, design wiki, or one-page design, helped by concept art.
- ★ **MDA framework:** **Mechanics → Dynamics → Aesthetics**. The designer can only change mechanics; the player feels aesthetics. So **decide the aesthetics first and work backwards** ("backpropagate the design").
- ★ **Seven problem-solving methods**, each with one game: quick iterations (Diablo), identify the constraints (Halo 3), double or cut in half (Civilization), flipping the design (Shovel Knight), solve the problem elsewhere (The Last of Us), solving multiple problems at once (New Super Mario Bros. Wii), study player behaviors (Gears of War).
- **Zelda: Breath of the Wild open world:** one big lure (towers) made the world feel linear, so the designers used many small landmarks, the "triangle rule" for terrain, powerful enemies and rain to steer the player while keeping the feeling of freedom.
- **Lab W5:** block out a level with grey boxes first (prototype pass), then mesh, light and polish.

| Question the exam asks | Tool from this lecture |
|---|---|
| "Explain the MDA framework in your own words" | Part 10: three layers, the causal chain, designer vs player view, backpropagation, one worked game |
| "Is feature X good or bad for game Y? Use MDA" | Part 10 plus the template in "How this gets examined": aesthetic goal → dynamics the feature creates → verdict |
| "Analyse this game design" (screenshot or description) | The 7-step analysis template: audience, needs, aesthetics, verbs, dynamics, agency and feedback, one fix |
| "Why is this game fun?" | Natural Funativity (physical / mental / social) and Maslow's needs |
| "What type of player would enjoy this?" | Bartle's 4 types, Fullerton's 10 types, hardcore vs casual |
| "How is a game different from a movie?" | Agency, possibility space, rules, feedback (Part 6) |
| "The design has problem P. How would you fix it?" | One of the seven problem-solving methods, with its game example |
| "How should a team document a design?" | Design bible vs wiki vs one-page design, pros and cons |
| "How do you guide a player in an open world without forcing them?" | Zelda case study: landmarks, triangle rule, enemies, weather |
| "What is level prototyping / blockout?" | Lab W5 section (Part 14) |

---

## Words you need

| Term | Slide wording | In plain words |
|---|---|---|
| Lens | "we need to use different angles (or lenses) to explain the design" | One viewpoint for judging a design. No single lens is complete. |
| Fun | "the feeling of enjoying yourself; activities that you enjoy" (Oxford) | The goal of a game, but too vague to design with. |
| Natural Funativity Theory | "All fun derives from practicing survival and social skills" | We enjoy what once kept our ancestors alive: hunting, gathering, getting along with the tribe. |
| Maslow's hierarchy of needs | "the needs can be formed into a hierarchy" | A five-layer pyramid of human needs. A game should know which layer it serves. |
| Target audience | "Group of expected consumers" | The people the game is made for. |
| Heavy users | "numeric minority of potential users responsible for majority of sales" | A small group that brings most of the money. |
| Hardcore / casual gamer | "Heavy video game players" / "All other gamers" | Hardcore players play long and tolerate frustration. Casual players are everyone else. |
| Bartle's player types | Killer, Achiever, Socializer, Explorer | Four motives for playing: beat people, collect progress, meet people, discover the world. |
| Escapism | "Different games provides channel for people to fulfill different needs" | Stepping out of everyday life into the game. The slide says this is not negative. |
| HCI | "we need to care about technology and psychology simultaneously" | Human–computer interaction. A game is technology that must work on a human mind. |
| Agency | "Game has agency" | The player's power to make choices that change what happens. |
| Possibility space | "Players are exploring a possibility space" | The set of everything that can happen in a game under its rules. |
| Value structure | "A game with no rules does not work because there is no value structure" | Rules that say which outcomes are good and which are bad. |
| Feedback | "only small subspaces provide feedback (reward)" | The game's response that tells you how well you are doing. |
| Game space | "Combining them together, it forms into a game space" | The possibility spaces of all games put together. Designers search it for new fun regions. |
| Prototype | "We make design decision based on the prototype" | A rough, quick version built to test an idea. |
| Throwaway / evolutionary prototype | "Throwaway is useful for gameplay; evolutionary is useful for technical" | Throwaway: test then discard. Evolutionary: keep building on it until it becomes the product. |
| Verb | "verbs, which constitute operative action" | One thing the player can do (move, jump, shoot). |
| GDD | "Written, descriptive model of the game" | Game Design Document: the written description of the game. |
| Design bible | "massive text-heavy documents (that can go up to 100+ page)" | One huge document covering everything. |
| Design wiki | "a Wikipedia-like website to organize all the design documentation" | Many small linked pages that the team edits. |
| One-page design | "proposed by Stone Librande" | The whole design drawn on one page as a labelled picture. |
| Concept art | "providing a preview of the direction of the game" | Early drawings that show how the game should look and feel. |
| Mechanics (MDA) | "the in-game components, i.e. data representation and algorithm" | The rules, numbers and actions the designer builds. |
| Dynamics (MDA) | "run-time behavior of mechanics acting on player's input and other mechanics' output" | What actually happens during play when the rules meet the player. |
| Aesthetics (MDA) | "the desirable emotional responses evoked in the player, given the dynamics" | The feelings the game is meant to create. Not graphics. |
| Backpropagate the design | "Decide this first!" (pointing at Aesthetics) | Choose the feeling first, then the behaviour that gives it, then the rules that give that behaviour. |
| Landmark / lure | "Lure the player with landmark towers" | A visible object that pulls the player toward it. |
| Triangle rule | "The terrain follows a 'Triangle rule' to not overwhelm the player" | Terrain is built from triangle-shaped hills that hide what is behind them and reveal it as you move. |
| Blockout (greybox) | Lab: "a rough design of the level first" | A level built from plain boxes to test layout before any art is made. |

---

## Part 1 — There is no single theory of game design (slide 2)

> **In plain words.** No formula makes a good game. If one did, all games would look the same. So a designer judges a design from several viewpoints, like a doctor who uses several tests. The exam likes answers that name the viewpoint first.
>
> **Words in this part.** *unified theory* = one single explanation that covers everything. *lens* = one viewpoint for judging a design. *quantifiable* = possible to measure with numbers. *novel* = new and different from before. *creative process* = work that needs new ideas, not a fixed recipe.

**Slide says:**

- "There is no unified theory or process"
- "It is ultimately a creative process."
- "An creativity by definition, cannot be quantifiable. Because if it is quantifiable, it is not something novel"
- "Thus, when viewing game design, we need to use different angles (or lenses) to explain the design."

**In plain words.** No formula turns out a good game. If there were one, every game from it would be the same, and so not new. So a designer explains and checks a design from several viewpoints. Each model in this lecture is one such viewpoint:

```
              one game design
                     |
   +-----+-----+-----+-----+-----+-----+
   |     |     |           |     |     |
 fun?  needs? player    agency  MDA   problem
(P/M/S)(Maslow) types  +feedback      solving
```

**Why it matters in the exam.** An analysis answer is stronger when it names the lens first ("Using the MDA framework…", "In terms of Bartle's player types…") and then applies it.

**Extra (beyond the slides).** The word "lenses" comes from Jesse Schell's book *The Art of Game Design: A Book of Lenses*, which is the first reference on slide 101.

---

## Part 2 — Why do we play games? Human psychology (slides 3–11)

> **In plain words.** This part asks why humans enjoy games. The answer: we enjoy practice for survival, as a kitten enjoys chasing a ball. Fun comes in three kinds: physical, mental and social. The exam asks which kind a game gives and why.
>
> **Words in this part.** *fun* = the feeling of enjoying yourself. *Natural Funativity Theory* = all fun comes from practising survival and social skills. *hunter/gatherer* = a person who lived by hunting animals and collecting plants. *tribal* = living in a small close group. *stamina* = how long your body can keep working hard. *pattern matching* = noticing that things repeat or fit together. *MMO* = massively multiplayer online game, with very many players together. *powerup* = an item that gives the player a temporary boost. *in modern guise* = in a new form for today. *multipurpose fun* = one activity that gives physical, mental and social fun together.

### 2.1 What is fun? (slide 4)

**Slide says:** Oxford Dictionary: fun is "the feeling of enjoying yourself; activities that you enjoy". "The goal is clear, but it does not help too much": the goal is to "make the game fun to play", "But how?"

The slide then says it is more important to do three things:

1. "consider underlying reasons - why do we have the positive feelings (e.g., enjoyment)?"
2. "learn from good games - why is the game fun to play?"
3. "design the experience for the target audiences - what do the players want/expect?"

**In plain words.** "Make it fun" is a goal, not a method. To get a method, ask why humans feel enjoyment (Part 2 and 3), study existing good games (Part 7 and 11), and know who you are designing for (Part 4).

Memory hook: **Reasons, References, Audience**.

### 2.2 Games as evolutionary roots (slides 5–6)

**Slide 5** shows three photos under the words "Animals play": a lion cub pouncing, a kitten batting at something, and babies playing with a carer. The point: play is not a human invention. Young animals do it by instinct.

**Slide 6 says:**

- "Our distant past (hunters / gatherers - e.g., woods, fruits, etc.)"
- "Young mammals play to learn basic survival skills"
- "Games are organized play 'with rewards' in a safe environment"
- "Human entertainment is also at its heart about learning how to survive"
- "Mating and social rules also critical 'for survival'"

**In plain words.** A kitten that chases a ball is practising hunting with no risk. A game is the same thing made formal: practice, with rewards, where failing does not hurt you.

**Slide example.** A drawing of prehistoric people hunting a mammoth sits next to a screenshot of **Monster Hunter** (a hunter fighting a huge beast). The design point: a modern hit game is the old survival activity "in modern guise".

**Extra example (beyond the slides).** Hide-and-seek practises hiding from a predator and tracking prey. Dead by Daylight sells the same activity as a video game.

### 2.3 ★ Natural Funativity Theory (slide 7)

**Slide says:** "All fun derives from practicing survival and social skills."

- "For most of our species' history we were tribal hunter/gatherers"
- "Current popular games reflect this":
  - "Shooters, wargames = hunting"
  - "Powerups, resources = gathering"
  - "Sims, MMO = social, tribal interaction"
- "Key skills relate to early human context, but often in modern guise"
- "Three overlapping 'fun' categories: Physical, Mental, and Social"

```
        Physical            Mental
        (body)              (brain)
           \                 /
            \   overlap =   /
             \  multipurpose/
              \    fun     /
               \          /
                 Social
                (tribe)
```

Memory hook: **Body, Brain, Buddies** = Physical, Mental, Social.

**Extra (beyond the slides).** The theory is usually credited to the game designer Noah Falstein. The slides do not name him.

### 2.4 Physical fun (slide 8)

**Slide says:**

- "Sports generally enhance our strength, stamina (power), coordination skills"
- "Exploration is fun": "Both of local area and knowledge of exotic (interesting) places"
- "Hand/eye coordination and tool use are often parts of fun activities - crafts, shooting, etc."
- "Physical aspect (jumping, kicking, etc.) to gathering 'stuff'"

**In plain words.** Anything that trains the body or its control: moving, aiming, timing, using tools, and exploring a place. Note that **exploration counts as physical fun** on this slide (knowing your territory was a survival skill).

**Slide examples.** A basketball video game (source label: EA) and a Nintendo Mario tennis game showing "NICE SHOT". Both are sports turned into hand/eye coordination tasks.

**Extra example (beyond the slides).** Beat Saber: the fun is almost purely timing and body coordination.

### 2.5 Mental fun (slide 9)

**Slide says:**

- "Our large brains make humans unique, and pure abstract reasoning practice is fun"
- "Pattern matching and generation": "Music, Art, and Puzzles are all pattern based"
- "Gathering also has mental aspect": "e.g., categorizing and identifying patterns"

**In plain words.** Thinking is fun when it is practice in spotting and making patterns. Sorting and collecting also belong here, because sorting what you gathered is a pattern task.

**Slide examples.** **Civilization VI** (a hex-map strategy game: planning and reasoning) and **Monument Valley** (an impossible-geometry puzzle game: spotting visual patterns).

**Extra example (beyond the slides).** Tetris is pure pattern matching. Completing a Pokédex is "gathering with a mental aspect".

### 2.6 Social fun (slide 10)

**Slide says:**

- "Storytelling is a social activity": "A way to learn important survival and social lessons (rules, norms, behaviors) from others"
- "Gossip, sharing information with friends (many people rely on this for survival!)"
- "Flirting (attract opposite sex), showing off, finding mates is a key interest in social fun"

**In plain words.** Stories, chatting, showing off and finding partners are all practice at living in a group. Note that **storytelling is filed under social fun** on this slide.

**Slide example.** A raid in an **MMORPG** (many players fighting one boss, with chat windows open). The design point: the game is a place for tribe behaviour.

**Extra example (beyond the slides).** Animal Crossing: visiting a friend's island and showing off your house is social fun with no combat at all.

### 2.7 Multipurpose fun (slide 11)

**Slide says:**

- "Many fun activities have physical, social and mental aspects in combination"
- "Games that mix these aspects tend to be very popular"
- "Incorporate ways to practice these skills to increase the popularity of games"

**Slide example (important, it is labelled on the slide).** A multiplayer hunt in **Monster Hunter**:

| Part of the screenshot | Label on the slide | Why |
|---|---|---|
| The party list with other players' names | "social" | You hunt as a team. |
| The attack hitting the monster | "physical" | Timing, aiming, dodging. |
| Two hunters in matching armour sets | "mental + social?" | Choosing and crafting gear is planning (mental). Wearing it is showing off (social). |

**Extra example (beyond the slides).** Pokémon GO: walking outside (physical), collecting and sorting creatures (mental), raids and trading (social).

**Design rule to remember:** if a game is weak in one of the three, adding a way to practise that skill tends to widen its appeal.

---

## Part 3 — Maslow's hierarchy of needs (slide 12, marked "Recall")

> **In plain words.** Maslow said human needs form a pyramid with five layers. A game is a safe place to meet a need. The exam asks which layer a game serves and what in the game serves it.
>
> **Words in this part.** *hierarchy* = a ranking from lowest to highest. *Physiological* = needs of the body: food, water, shelter, warmth. *Safety* = feeling secure and free from fear. *Belonging-Love* = having friends, family and a group. *Self-Esteem* = feeling skilled and respected. *Self-Actualization* = using your talent and creativity fully. *basic needs* = the bottom two layers. *psychological needs* = the middle two layers. *MMORPG* = online role-playing game with very many players. *sandbox game* = a game where you build and play freely.

**Slide says:** "Game, of course, is trying to fulfill the need of humans. And the needs can be formed into a hierarchy." In a red box: **"Game design is about needs"**.

The pyramid on the slide, from top to bottom:

```
                    /\
                   /  \
                  /Self-\
                 /Actual-\                 Self-fulfillment needs
                / ization \
               /-----------\
              / Self-Esteem \              Psychological needs
             /---------------\
            / Belonging-Love  \            Psychological needs
           /-------------------\
          /       Safety        \          Basic needs
         /-----------------------\
        /     Physiological       \        Basic needs
       /---------------------------\
```

| Layer (top to bottom) | Keywords on the slide | Group |
|---|---|---|
| Self-Actualization | Pursue Inner Talent · Creativity · Fulfilment | Self-fulfillment needs |
| Self-Esteem | Achievement · Mastery · Recognition · Respect | Psychological needs |
| Belonging-Love | Friends · Family · Spouse · Lover | Psychological needs |
| Safety | Security · Stability · Freedom from Fear | Basic needs |
| Physiological | Food · Water · Shelter · Warmth | Basic needs |

**"During game design, ask yourself":**

- "What needs my game is fulfilling?"
- "How can my game fulfill the needs better?"

**Slide examples** (each written with a question mark, so they are suggestions, not rules):

| Genre | Need on the slide | Why (plain) |
|---|---|---|
| MMORPG | Belonging-Love? | Guilds and parties give friends and a group. |
| Strategy game | Self-Esteem? | Winning by skill gives achievement and mastery. |
| Sandbox game | Self-Actualization? | Free building lets you use creativity. |

**Extra examples (beyond the slides).** A ranked ladder (League of Legends) feeds Self-Esteem through recognition. Minecraft creative mode feeds Self-Actualization. A survival game such as Don't Starve simulates the two bottom layers (food, shelter, safety) so that meeting them feels rewarding.

Memory hook, bottom to top: **P-S-B-E-A** = "**P**lease **S**ave **B**efore **E**very **A**ttempt" (Physiological, Safety, Belonging, Esteem, Actualization).

---

## Part 4 — Audiences and player types (slides 13–20)

> **In plain words.** A game is made for a group of buyers, and different players want different things. This part gives two ways to sort players: Bartle's four types and Fullerton's ten types. In the exam you name the type and point to proof in the picture.
>
> **Words in this part.** *target audience* = the group of people the game is made for. *heavy users* = a small group that gives most of the sales. *Pareto distribution* = a pattern where a few give most of the result. *80/20 rule* = 20% of users give 80% of the sales. *square root* = the number that times itself gives N, such as 10 for 100. *hardcore gamer* = a player who plays heavily and accepts difficulty. *casual gamer* = any other player, usually playing in short sessions. *visceral* = a quick, gut-level reaction, not a thought. *threshold for frustration* = how much annoyance a player accepts before quitting. *MODs* = changes that players make to a game. *killer, achiever, socializer, explorer* = Bartle's four types: beat others, collect progress, meet people, discover. *Competitor, Collector, Joker, Artist, Director, Storyteller, Performer, Craftsman* = Fullerton's other types, from winning to building and showing off.

### 4.1 Audiences (slide 13)

> **How to read this.** The slide uses two rules about who brings the sales. For the square-root rule: first find the group size N. Second, take the square root of N. Third, that many people give about 50% of the result. For 10,000 players, the square root is 100. For the 80/20 rule: first find N. Second, take 20% of N. Third, those players give about 80% of the sales.

**Slide says:**

- **Target audience:** "Group of expected consumers"
- **Heavy Users:** "Those of the numeric minority of potential users responsible for majority of sales of any product". "Pareto distribution (50% of result comes from the square root of a group) or '80/20 rule'"
- **Hardcore gamer:** "Heavy video game players"
- **Casual gamer:** "All other gamers"

**In plain words.** A few people buy most of the product. The slide gives two ways to say it:

```
Square-root version:  a group of N people  ->  about √N of them give 50% of the result
                      N = 10,000 players   ->  √10,000 = 100 players give half the result

80/20 rule:           20% of the users give 80% of the sales
```

So the designer must know who the heavy users are, because they pay for the game.

**Extra example (beyond the slides).** In free-to-play mobile games a small share of players (often called "whales") provides most of the revenue.

### 4.2 Typical assumptions of the hardcore (slide 14)

**Slide says** the typical assumptions are that hardcore players:

- "Play games over long sessions", seeking four kinds of experience:
  - **Internal experience:** "Enjoyment from visceral (or autonomic) activities"
  - **Hard fun:** "Challenge of strategy and problem solving"
  - **Easy fun:** "Intrigue and curiosity - exploration and adventure"
  - **Social experience:** "Stimulating social faculties – competition, teamwork, bonding, and recognition"
- "Discuss games frequently and at length"
- "Knowledgeable about the industry - they know what the industry can deliver"
- "Higher threshold for frustration (e.g., Ghost of Tsushima)"
- "Desire to modify or extend games creatively (e.g., via MODs)"
- "Have the latest game systems (e.g., virtual reality)"
- "Engage in competition with themselves, the game, and others"

**In plain words.** Hardcore players invest time, money and effort, accept difficulty, and judge a game against what they know the industry can do. A casual audience is the opposite: short sessions, low tolerance for frustration, simple controls.

**Slide example.** Ghost of Tsushima is named for "higher threshold for frustration": its sword duels punish mistakes, and hardcore players accept that.

**Extra example (beyond the slides).** Elden Ring (hardcore: repeated boss deaths are part of the appeal) against Candy Crush (casual: a level takes a minute or two and can be played with one finger).

Memory hook for the four experiences: **I-H-E-S** = "Internal, Hard, Easy, Social".

### 4.3 ★ Bartle's four player types (slide 15)

> **How to read this.** The grid has two lines. The top-to-bottom line runs from acting (top) to interacting (bottom). The left-to-right line runs from players (left) to world (right). First ask: is this player focused on other players or on the world? Second ask: do they act on it or interact with it? Top left is Killer, top right is Achiever, bottom left is Socializer, bottom right is Explorer. The percentages are the shares shown on the slide.

**Slide says:** "According to Richard Bartle, there are four player types."

| Type | Slide wording | Share shown in the slide's diagram |
|---|---|---|
| **Killer** | "Want to win and defeat anyone else" | <1% |
| **Achiever** | "Want to gain points, higher levels, badges and equipments" | ~10% |
| **Socializer** | "Want to play with other people" | ~80% |
| **Explorer** | "Want to discover new areas in the game world" | ~10% |

The diagram on the slide is a 2×2 grid. The vertical axis runs from **acting** (top) to **interacting** (bottom). The horizontal axis runs from **players** (left) to **world** (right).

```
                     acting
                       |
        KILLER         |        ACHIEVER
   (acts on players)   |   (acts on the world)
        <1%            |         ~10%
                       |
 players --------------+-------------- world
                       |
      SOCIALIZER       |        EXPLORER
 (interacts with       |  (interacts with
     players)          |     the world)
        ~80%           |         ~10%
                       |
                   interacting
```

**How to read the grid.** Ask two questions. Is the player interested in other **players** or in the game **world**? Does the player want to **act on** it (impose themselves) or **interact with** it (take part, learn)? Killers act on players. Achievers act on the world. Socializers interact with players. Explorers interact with the world.

Memory hook: clockwise from top-left, **K-A-E-S** = "**K**ill, **A**chieve, **E**xplore, **S**ocialize".

**Extra examples (beyond the slides).** One feature for each type in an MMO: PvP arena (Killer), achievement list and gear score (Achiever), guild chat and emotes (Socializer), hidden areas and lore books (Explorer). A design that serves all four keeps more kinds of player.

### 4.4 Fullerton's player types (slide 16)

**Slide says:** "According to Game Design Workshop by Tracy Fullerton, we have these types of players. Not exhaustive."

| Type | Slide wording |
|---|---|
| The Competitor | "Plays to best other players, regardless of the game" |
| The Explorer | "Curious about the world, loves to go adventuring; seeks outside boundaries—physical or mental" |
| The Collector | "Acquires items, trophies, or knowledge; likes to create sets, organize history, etc." |
| The Achiever | "Plays for varying levels of achievement; ladders and levels incentivize the achiever" |
| The Joker | "Doesn't take the game seriously—plays for the fun of playing; there's a potential for jokers to annoy serious players, but on the other hand, jokers can make the game more social than competitive" |
| The Artist | "Driven by creativity, creation, design" |
| The Director | "Loves to be in charge, direct the play" |
| The Storyteller | "Loves to create or live in worlds of fantasy and imagination" |
| The Performer | "Loves to put on a show for others" |
| The Craftsman | "Wants to build, craft, engineer, or puzzle things out" |

**In plain words.** A longer list than Bartle's, with creative types (Artist, Craftsman, Storyteller, Director, Performer) that Bartle's four do not cover. "Not exhaustive" means more types may exist.

Memory hook (10 types): **C-E-C-A-J / A-D-S-P-C** = "Competitor, Explorer, Collector, Achiever, Joker" then "Artist, Director, Storyteller, Performer, Craftsman". The first five are about how you play. The last five are about what you make.

**Extra examples (beyond the slides).** Speedrunners are Competitors and Achievers. Players who build working computers in Minecraft are Craftsmen. Streamers are Performers.

### 4.5 The four quiz slides (slides 17–20)

These slides only show pictures and a question. The slides give no answer, so the answers below are reasoned from the definitions above.

| Slide | Picture | Question | Reasoned answer |
|---|---|---|---|
| 17 | 跑 Online (an online foot-racing game). The race screenshot shows "1st", a lap counter and a list of other racers. | "What type of player is this?" | **Killer** (Bartle) / **Competitor** (Fullerton): the whole game is about beating other players. Unlocking outfits also serves the Achiever, and racing with friends serves the Socializer. |
| 18 | **The Sims 4** cover and a large, detailed house built by a player. | "What type of player is this?" | **Artist** and **Craftsman** (designing and building a house), **Storyteller** and **Director** (creating and directing Sims' lives). In Bartle's grid the nearest fit is Explorer or Socializer, which shows why Fullerton's longer list is useful. |
| 19 | **Planet Coaster** cover and a player-built castle park named "Volvara". | "What type of player is this?" | **Artist** and **Craftsman** (building), and **Performer** (the creation is shared for others to admire). |
| 20 | **Quarantine Zone** (first-person view at a checkpoint, a scanner in hand, a survivor waiting to be inspected). | "What needs does this game fulfill?" | The player guards a camp and decides who may enter. That maps to **Safety** (keeping threats out, security and control) and **Self-Esteem** (authority, mastery of a skilled job, respect). |

**How to answer this kind of question in the exam.** Name the type or need, then point to the feature in the picture that proves it: "Competitor, because the screen shows a rank ('1st') and a list of rivals."

---

## Part 5 — Escapism, and "Game is HCI" (slides 21–22)

> **In plain words.** People call games escapism, which means leaving everyday life. The lecture says this is fine, because a game can meet needs that daily life does not. It also says games are hard to build because you must handle technology and the human mind together.
>
> **Words in this part.** *escapism* = stepping out of everyday life into another world. *HCI* = human-computer interaction: how people and computers work together. *virtuality* = a world that exists only on a screen. *cognition* = thinking, remembering and understanding. *motivation* = the reason a person wants to act. *perception* = how the senses notice the world. *UX* = user experience: how using the product feels. *AI* = artificial intelligence: computer-controlled characters or decisions. *fps* = frames per second: how many pictures the screen shows each second.

### 5.1 Escapism (slide 21)

**Slide says:** "Escapism here is not negative here." It then quotes *Digital Games and Escapism*: digital games are seen as escapist "on two counts":

1. "they are the shining proponents of cutting edge virtuality, embodying the alluring unreality of something erroneously conceived of existing on the other side of a screen."
2. "a common perception of play and games as opposite of seriousness and work and somehow set apart from the ordinary, everyday life."

And the slide's own conclusion: **"Different games provides channel for people to fulfill different needs."**

**In plain words.** People call games "escapist" for two reasons: games are virtual worlds behind a screen, and play is seen as the opposite of work. The lecture's view is that escaping is fine, because the game is a channel to meet needs (Part 3) that everyday life may not meet.

**Extra example (beyond the slides).** Stardew Valley lets an office worker meet Belonging (village friendships) and Self-Esteem (a farm that grows through their effort).

### 5.2 Game is HCI (slide 22)

**Slide says:** "Game development can be difficult because we need to care about technology and psychology simultaneously."

The slide shows two overlapping circles. The overlap is where play happens.

```
        TECHNOLOGY                               PSYCHOLOGY
   .---------------------.-----------------.---------------------.
  /                     /        PLAY       \                     \
 /  Narrative:         /  Storytelling:      \   Cognition         \
|   game world/       |   place, role,        |   Emotions          |
|   setting/content   |   fantasy             |   Motivation        |
|  Mechanics:         |  Dynamics: decisions, |   Attention         |
|   choices, goals,   |   challenge,          |   Perception        |
|   rules             |   achievement         |   Past experiences  |
|  Graphics           |  UX: Quality,         |                     |
|  Interface: looks,  |   Intensity, Meaning, |                     |
|   sound, ways of    |   Value, Extensity    |                     |
 \  interacting       \  Interaction:        /                     /
  \ AI                 \  adventure, collect,/                    /
   '--------------------'  co-ops, compete '--------------------'
```

**In plain words.** The left circle is what developers build (narrative content, mechanics, graphics, interface, AI). The right circle is what is inside the player's head (cognition, emotions, motivation, attention, perception, past experiences). The middle (play, dynamics, UX, interaction) exists only when the two meet. Notice that **Mechanics sits on the technology side and Dynamics sits in the overlap**. That matches MDA in Part 10: mechanics are built, dynamics happen during play.

**Extra example (beyond the slides).** A 60 fps frame rate (technology) matters because human perception (psychology) notices delay between a button press and the response.

---

## Part 6 — What is a game? Agency, rules and feedback (slides 23–32)

> **In plain words.** A game differs from a film because the player makes choices. But choice alone is not enough. A game needs rules that make some choices better than others, and feedback that tells the player how they are doing. The exam asks for this three-part checklist.
>
> **Words in this part.** *linear* = one fixed order that the audience cannot change. *agency* = the player's power to make choices that matter. *possibility space* = everything that can happen under the rules. *value structure* = rules that say which results are good or bad. *feedback* = the game's response that tells you how you are doing. *reward* = a good result that the game gives you. *subspace* = a small part of a larger space. *short-term, mid-term, long-term* = feedback within seconds, minutes and hours. *MS Paint* = a drawing program with endless choices but no goals.

Slides 23–32 build one argument: what separates a game from other entertainment, and what must be present for a game to work.

### 6.1 Entertainment vs game (slides 24–25)

**Slide 24 asks:** "Are books and movie fun?" The pictures are the *Sonic the Hedgehog 3* film poster, *Game of Thrones* (TV poster and book cover) and *Harry Potter* (film poster and book cover). The answer is yes. So "fun" alone does not define a game.

**Slide 25 says:** "What are their differences?" "Books and movies are linear entertainment." The pictures pair the Sonic film poster with a Sonic game, and *The Super Mario Bros. Movie* poster with *Super Mario Galaxy*.

**In plain words.** Linear means there is one fixed order of events and the audience cannot change it. The slide uses the same characters twice on purpose: Sonic in a film is watched, Sonic in a game is controlled.

**Extra example (beyond the slides).** The Witcher exists as novels, a TV series and games. Only in the games does the audience decide what Geralt does.

### 6.2 ★ A game has agency (slides 26–29)

**Slide 26 says:** "Game has agency." "Players are exploring a possibility space." The picture is a chess set inside an irregular closed outline. The outline is the possibility space: every position and every game of chess that the rules allow.

```
        .-~~~~~~~~-.
     .-'            '-.
    /    all the chess  \       the outline = the possibility space
   |     games that the  |      the rules draw the outline
    \    rules allow    /       the player moves around inside it
     '-.            .-'
        '-~~~~~~~~-'
```

**Slide 27 asks:** "Does it mean more agency the better? Imagine we are playing a game with no rules." The picture is the same outline, now empty.

**Slide 28 answers:** "A game with no rules does not work because there is no value structure."

**In plain words.** With no rules, every action is as good as every other. Nothing is a good move or a bad move, so choices mean nothing. Rules create value: checkmate is good, losing your queen is bad.

**Slide 29:** "Let us take a look at another example, MS paint. Is it fun? We have infinite possibilities!" The picture is MS Paint with a child-style house drawing. MS Paint gives almost unlimited agency, and yet most people do not find it fun for long. The next slide says why.

**Extra example (beyond the slides).** Children playing "the floor is lava" add one rule to a living room, and the room becomes a game. The rule gave the space a value structure.

### 6.3 ★ A game requires feedback (slides 30–32)

> **How to read this.** The first picture is a map. Each point on the flat plane is one possible drawing in MS Paint, and height means reward. The plane is flat nearly everywhere, so you cannot tell if you improved. The second picture is a mountain with slopes everywhere, so each small step shows if you went up or down. The loops picture reads left to right as time: 10 seconds, 10 minutes, 1 hour, 10 hours. Each loop ends in success or failure.

**Slide 30 says:** "The possibility space is super large, but only small subspaces provide feedback (reward). It lacks feedback."

The picture is a flat blue plane with three thin spikes. Above the spikes are three pictures: the Mona Lisa, a simple flower drawing and a painting in the style of Van Gogh's Starry Night. Read it as a map: each point on the plane is one possible picture, and height is reward. Almost every picture you can make in MS Paint gets no reward. Only a few tiny spots do.

**Slide 31 says:** "We need something that provides feedback." The picture changes to a rugged mountain landscape, then the same landscape with a red path drawn up it. In a game, the ground slopes everywhere. Each small step tells you whether you went up or down, so you can find a path.

```
MS Paint (slide 30)                         A game (slide 31)

reward                                      reward
  ^     |          |        |                 ^            /\
  |     |          |        |                 |      /\   /  \    /\
  |     |          |        |                 |  /\ /  \_/    \  /  \
  |_____|__________|________|____             |_/  V           \/    \__
   flat almost everywhere:                     slopes everywhere:
   you cannot tell if you improved             every step gives a signal
```

**Slide 32 says:** "We need provide feedback, both short-term and long-term."

| Time scale | Slide's example |
|---|---|
| Short-term | "I can move the character" |
| Mid-term | "My character survives" |
| Long-term | "I beat the boss" |

The picture shows a time arrow, "Success" along the top and "Failure" along the bottom, and four nested loops starting from a brain, labelled **10 sec, 10 min, 1 hr, 10 hrs**. Each loop leaves the brain, runs for its length of time and comes back with a result: success or failure.

```
TIME ---------------------------------------------------------->

Success   | | |  |   |     |        |            |

 (brain)  o--( 10 sec )
          o--------( 10 min )
          o------------------( 1 hr )
          o------------------------------------( 10 hrs )

Failure   | | |  |   |     |        |            |
```

**In plain words.** A good game answers the player at every time scale at once: within seconds (did my button press work?), within minutes (did I survive this room?), within hours (did I beat the boss, finish the story?). If any scale is missing the player feels lost (no short-term feedback) or aimless (no long-term goal).

**Extra example (beyond the slides).** Tetris. Short-term: the piece rotates and drops when you press. Mid-term: a line clears. Long-term: the level number and the speed rise, and you chase a high score.

### 6.4 Putting slides 23–32 together

```
book / film :  no agency                               -> linear entertainment
no rules    :  agency, but no value structure          -> not a game
MS Paint    :  huge agency, almost no feedback         -> a tool, not a game
a game      :  agency + rules (value structure) + feedback at several time scales
```

Use this as a checklist in an analysis: What can the player choose? What makes a choice good or bad? How and when does the game tell them?

---

## Part 7 — Exploring game designs (slides 33–35)

> **In plain words.** Put every game's possibility space together and you get the game space. A designer searches it for a new fun region. A good start is to look at known games and explore near them. Sometimes the fun region is found by accident.
>
> **Words in this part.** *game space* = all the possibility spaces of all games together. *subspace* = a smaller region inside a larger space. *novel* = new and different from before. *game references* = known games that you study before designing. *unintended exploration* = finding something fun by accident. *SimCity* = a city-building game that began as a side tool. *peak* = a high point on the map, here a known fun design.

**Slide 33 says:** "Each game has its own possibility space. Combining them together, it forms into a game space." The left picture shows separate blobs, each holding one game (card games, checkers, chess, backgammon, Monopoly, Chutes and Ladders). The right picture shows one large blob labelled "Game Space" holding all of them, plus sports.

**Slide 34 says:** "The job of a game designer is to search for a novel subspace that is 'fun to play'." "Game Design 101: Look for game references."

The picture is the mountain landscape again. Known games (chess, checkers, backgammon) sit on some peaks. Red question marks sit on other peaks.

```
fun
 ^        ?         chess        ?       checkers
 |       /\          /\         /\         /\          ?
 |      /  \   ?    /  \       /  \       /  \        /\
 |  ___/    \_/\___/    \_____/    \_____/    \______/  \___
 +-------------------------------------------------------------> game space
        peaks with a game = known fun designs
        peaks with a "?"  = fun designs nobody has made yet
```

**In plain words.** The space of all possible games has many fun regions. Some are already taken. The designer's job is to find a new one. The practical way to start is to stand on a known peak (a reference game) and explore near it. That is why "look for game references" is called Game Design 101.

**Slide 35 says:** "Unintended exploration of game design. Maxis tried to make a helicopter game, the tool for creating the city is more fun. So, they turn it into a game." The pictures are SimCopter and **SimCity**.

**Design point of the SimCity example.** A fun region can be found by accident. The team noticed that building the city was more fun than the game they had planned, and followed the fun.

**Extra (beyond the slides).** In the usual telling of this story the helicopter game was *Raid on Bungeling Bay*, and its level editor grew into SimCity. In the exam, use the slide's wording.

**Extra example (beyond the slides).** Combos in Street Fighter II started as an unplanned side effect of the game's timing. The designers kept them, and combos became a core part of fighting games.

---

## Part 8 — Specifying a game (slides 36–40, slides 37–40 marked "Recall")

> **In plain words.** Design means making many decisions, but you cannot imagine exactly how a game feels. So you build rough prototypes and test them. You also list the verbs, the actions the player can do. The exam asks about prototype types and about how few verbs can give depth.
>
> **Words in this part.** *prototype* = a rough, quick version made to test an idea. *throwaway prototype* = one you test and then discard; good for gameplay. *evolutionary prototype* = one you keep building until it is the product; good for technical work. *physical prototype* = made of paper, cards or tokens. *digital prototype* = made to run on a computer. *spiral development model* = a process that repeats plan, build, test and improve. *rapid prototyping* = building test versions very quickly. *verb* = one action the player can take. *operative action* = an action the player actually performs. *King* = a checkers piece that may also move backwards.

### 8.1 The nature of game design (slide 37)

The slide is a chain of boxes. Copy it as a flow:

```
What is game design?
        |
        v
"Game design is the act of deciding what a game should be"
        |
        v
Just think of a game idea then go?
        |
        v
"You need to make many game design decisions"      (e.g. tweaking the look / mechanic)
        |
        v
Make decisions, write them down, and implement?
        |
        v
"People do NOT have perfect imagination.
 We make design decision based on the prototype"    (i.e. spiral development model / rapid prototyping)
```

**In plain words.** Design is decision making. You cannot make good decisions purely in your head, because you cannot imagine exactly how a game will feel. So you build something small, play it, decide, and repeat.

**Extra (beyond the slides).** The spiral development model is a software process that repeats the same loop many times (plan, build a prototype, evaluate, refine), growing the product a little on each turn.

### 8.2 Prototyping (slide 38)

**Slide says:** "There are many types of prototypes."

| Split | Type | Slide wording |
|---|---|---|
| Throwaway vs evolutionary | Throwaway | "Throwaway is useful for gameplay" |
| | Evolutionary | "evolutionary is useful for technical" |
| Digital vs physical | Digital | "Digital gets close to final product, but takes longer development time" |
| | Physical | "Physical helps you focus on the game mechanic and is fast to create" |

The picture shows paper prototypes: cut paper cards, and a hand-drawn hex-grid board with small tokens.

**In plain words.**

- **Throwaway:** built quickly to answer one question ("is this mechanic fun?"), then discarded. Good for gameplay ideas, because most ideas fail and you do not want to keep bad code.
- **Evolutionary:** built properly and kept, growing into the final product. Good for technical parts (a network layer, a renderer) that are expensive to rewrite.
- **Physical:** paper, cards, dice, tokens. Fast, and it strips away graphics so you look only at the rules.
- **Digital:** runs on the computer. Closer to the real thing, slower to make.

**Extra example (beyond the slides).** Testing a card-battle system with handwritten index cards is a physical, throwaway prototype. A greybox level in Unreal (Lab W5) is a digital prototype.

### 8.3 Verbs in game design (slide 39)

**Slide says:**

- "In game design, an important concept is that you need to specify what you can do in the game."
- "We do this with verbs, which constitute operative action"
- "It is important to consider the number of verbs"

**Slide example: checkers has three verbs.**

1. **Move** a checker forward
2. **Jump** an opponent's checker
3. **Move** a checker backwards (King only)

**In plain words.** A verb is one action available to the player. Listing the verbs is the shortest way to specify a game. The count matters: few verbs make a game easy to learn, many verbs make it rich but hard to learn. Checkers shows that three verbs can already make a deep game.

**Extra example (beyond the slides).** Pac-Man has essentially one verb (move in four directions). Eating is automatic. The depth comes from the maze and the ghosts, not from more verbs.

### 8.4 Mixing with verbs (slide 40)

**Slide says:**

- "A verb can have multiple actions (jump vs jump higher)"
- "Verbs can mixed together for new actions"

**Slide example: Mario.** The left picture is the Super Mario 64 manual page on jumping: regular jump, continuous jump, triple jump, side somersault, wall kick, backward somersault, long jump. The right picture is a "Mario's Moves" table. Some rows from it:

| Move | Input shown on the slide |
|---|---|
| Jump | one button |
| High jump | "Press and hold" the jump button |
| Higher jump | "Jump while dashing" |
| Super jump | "Jump as you stomp on an enemy" |
| Crouch jump | jump "while crouching" |
| Wall jump | jump "while touching a wall in midair" |
| Ground-pound | down "while in midair" |

**Design point.** Mario has one main verb, jump. One verb gives several actions (short press vs long press). Mixing verbs gives new actions without new buttons: dash + jump = higher jump, crouch + jump = crouch jump, jump + wall = wall jump. This gives depth to expert players while a beginner still only needs "move" and "jump".

**Extra example (beyond the slides).** Rocket League has three main verbs: drive, jump, boost. Jump + boost in the air gives the aerial shot, which is the heart of high-level play.

---

## Part 9 — Game Design Documentation (slides 41–53)

> **In plain words.** A team writes its design decisions down so everyone builds the same game. This part compares three styles: a huge text bible, a wiki of small pages, and a one-page picture. Each has strong and weak points, and the exam asks you to compare them.
>
> **Words in this part.** *GDD* = Game Design Document: the written description of the game. *concept art* = early drawings showing how the game should look and feel. *stakeholder* = anyone who cares about the project, such as the team or the client. *design bible* = one huge document, 100 or more pages. *design wiki* = a website of many small linked pages. *one-page design* = the whole design drawn as one labelled picture. *template* = a fixed layout that you fill in. *scale up* = keep working well as the project grows. *licensing and IP* = the legal rights to use names and ideas. *competitive analysis* = a study of rival games. *scope* = how big the project is. *mind map* = a drawing of ideas linked like branches.

### 9.1 What a GDD is (slide 41)

**Slide says:**

- "Refer to as GDD by designers"
- "Methods vary widely"
- "Written, descriptive model of the game". "Depth varies according to the needs of the game"
- "A brief, general description of the game and the fundamental concepts"
- "May include": Concept statement · Goals and objectives · Core mechanics and systems · Competitive analysis · Licensing and IP information · Target platform and audience · Scope · Key features · Concept art · …

**In plain words.** The GDD is the written record of the design decisions, so the whole team builds the same game. There is no standard format.

Memory hook for the nine listed items: **"Concept, Goals, Core; Competition, Licence, Target; Scope, Features, Art"** (three groups of three, in slide order).

### 9.2 Concept art (slide 42)

**Slide says:**

- "Again, people do not have perfect imagination"
- "Concept art is critical in providing a preview of the direction of the game"
- "Allow quick exploration and refinement of ideas"
- "It also helps with communication across all stakeholders"

**Slide example.** Zelda artwork. On the left: a teaser illustration for *A Link Between Worlds*, and Link riding a motorcycle (drawn for a Mario Kart DLC pack) with its rough preliminary sketch underneath. On the right: a character design sheet for Link from *Twilight Princess* with many costume, face and wolf-form studies. The design point: a drawing is cheap, so the team can try many versions on one sheet ("quick exploration and refinement"), and a rough sketch already shows everyone the direction before any 3D work starts.

**Extra example (beyond the slides).** A studio paints three versions of a city (bright cartoon, dark realistic, pixel art) and picks one before building anything.

### 9.3 Zelda 1's design document (slide 43)

The slide shows two original planning sheets from the first Legend of Zelda (link to a Nintendo Life article). They are hand-drawn on graph paper: a planning sheet with a grid of tiles, and maps of rooms drawn tile by tile. The design point: documentation can be mostly pictures and maps, and it has been done on paper since the 1980s.

### 9.4 Game Design Bible (slides 44–47)

**Slide 44 says:**

- "A Design Bible refer to a massive text-heavy documents (that can go up to 100+ page)."
- "The idea is using a template that consider all aspects in a game development cycle (Visuals, mechanic, UI…)"
- "Each game designer or studio may have its own 'template'"

The template shown on the slide:

| 1. Game Mechanics | 2. User Interface | 3. Art and Video |
|---|---|---|
| Core Gameplay · Game Flow · Characters/Units · Gameplay Elements · Game Physics · Statistics · AI · Multiplayer | Flow chart · Functional Requirements · Mock-up · Buttons, icons, pointers | Goals, style, mood · 2D art and animation · 3D art and animation · Cinematics |
| **4. Sound and Music** | **5. Story** | **6. Level Requirements** |
| Goals, style, format · Sound effects · Music | Backstory and world · Character descriptions · Game text, dialog requirements · Sample scripts | Level Diagrams · Asset revelation schedule |

Memory hook for the six sections: **M-U-A-S-S-L** = "Mechanics, UI, Art, Sound, Story, Levels".

**Slide 45** shows the table of contents of the GDD for **GTA 1** as an example of a design bible. The page header reads "Race'n'Chase Game Design, Version 1.05, March 22, 1995" (Race'n'Chase was the game's working name). Its ten numbered sections are: Introduction, References, Target System, Development System, Specification (concept, story, game structure, players, action, objective, graphics, data storage), Gameplay (world, landscape, ground type, object types, police, control, physics), Front End, Development Tools, Team, Time. The design point: a bible is a formal, numbered, text document that tries to cover every aspect, including platform, tools, team and schedule.

**Slide 46** points to the design documents of **The Sims** and shows a page about "multi-tile objects" with a diagram of a couch split into tiles. The design point: a design bible goes down to very fine detail.

**Slide 47, pros and cons:**

| PROS | CONS |
|---|---|
| "Like, a bible for the game, a definitive source of information" | "Does not scale up" |
| "All the design is in the same place (the bible)" | "Difficult to manage updates" |
| "Creating the document = Designing the game" | "Difficult to search" |
| | "People do not read them" |

### 9.5 Game Design Wiki (slides 48–49)

**Slide 48 says:** "A Design Wiki refer to a Wikipedia-like website to organize all the design documentation." "Similarly, each game designer or studio may have its own 'template'."

**Slide examples.** A design wiki page for **Spore** (lists of links grouped under The Game, Planets, Multiplayer, The Creature, Space Travel) and a mind map for **The Simpsons Game** design document. Both show the design split into many small linked topics.

**Slide 49, pros and cons:**

| PROS | CONS |
|---|---|
| "Easy access" | "Require consistent maintenance" |
| "Easy to update" | "Hides design relationships" |
| "Bite-sized chunks" | |
| "Team contributions" | |
| "History tracking and accountability" | |

"Hides design relationships" means that when each system has its own page, nobody sees on one screen how the systems affect each other.

### 9.6 One-page design document (slides 50–52)

**Slide 50 says:** "One-page Design was proposed by Stone Librande, a former lead at Blizzard Entertainment."

**Slide examples.** "The World of DHack - Normal Difficulty" (a single page showing a town at the top and dungeon levels stacked below it as small maps, with notes beside each level) and an isometric building layout surrounded by icons. **Slide 51** adds "Notice that the concept art is mixed with game descriptions" and shows a page titled "Trader 3: The Llamaman of Gannet Island": a map in the centre with labelled areas (Entrance, Pyramids, Coliseum, Temple) and the text of each act written around it.

**In plain words.** The whole design, or one whole system, is drawn as one annotated picture. The picture carries the relationships; the short notes carry the details.

**Slide 52, pros and cons:**

| For the Designer | For the Team | CONS |
|---|---|---|
| "Forces a complete understanding" | "Make sure the design is seen by everyone" | "Unclear structure, requires creativity to express the design (but perhaps that is the point)" |
| "Forces concise design" | "Encourage participation and expressions" | "Difficult to express everything in details" |
| "Highlight relationships in the system" | | |
| "Aids problem-solving" | | |

### 9.7 ★ Comparing the three, and the lecturer's advice (slide 53)

| | Design bible | Design wiki | One-page design |
|---|---|---|---|
| Form | One huge text document, 100+ pages, fixed template | Website of small linked pages | One annotated picture |
| Best thing | Definitive, everything in one place | Easy to reach and update, team edits, history is tracked | Shows relationships, forces a concise and complete design, everyone sees it |
| Worst thing | Nobody reads it; hard to update and search; does not scale | Needs constant maintenance; hides relationships | Cannot hold every detail; no fixed structure |

Notice the mirror: the wiki **hides** design relationships, the one-page design **highlights** them.

**Slide 53 says:**

- "One of the important tasks of design is to **communicate ideas**"
- "Each method has its own pros and cons"
- "You should consider mix and match, and develop a design documentation style that works for you"
- "Personally, for small-scale project (your course project?), I suggest using only a one-page design document"

**Extra example (beyond the slides).** A mid-size team could keep a wiki for details (item stats, dialogue) and pin a one-page diagram of the core loop on the wall. That is "mix and match".

---

## Part 10 — ★★ The MDA framework (slides 54–66)

> **In plain words.** MDA is the most examined idea in this lecture. It says rules (mechanics) cause behaviour (dynamics), and behaviour causes feelings (aesthetics). The designer works backwards: choose the feeling first. Think of a recipe: the cook controls the ingredients, but the guest only tastes the result.
>
> **Words in this part.** *MDA* = Mechanics, Dynamics, Aesthetics. *mechanics* = the rules, data and actions the designer builds. *dynamics* = behaviour that appears at run time when people play. *aesthetics* = the emotions the game aims to give; not graphics. *run time* = the moment when the game is running and being played. *algorithm* = a list of steps a computer follows. *data representation* = how information is stored, such as numbers in a table. *media* = pictures, sound and text that present the game. *causal chain* = one thing causes the next, in order. *backpropagate* = work backwards from the result to the cause. *Sensation, Fantasy, Narrative, Challenge, Fellowship, Discovery, Expression, Submission* = the eight named kinds of fun in MDA. *durability* = how long an item lasts before it breaks. *immerse* = make the player feel fully inside the game. *playtest* = let real people play to see what happens.

This is the most examined part of the lecture. Section title on slide 54: "MDA Framework: A formal way of understanding game design."

### 10.1 What MDA is (slide 55)

**Slide says:**

- "MDA stands for Mechanics, Dynamics and Aesthetics"
- "It is a framework by academics + game designer"
- "Its purpose is to provide a framework to analyze games better"

The picture is the first page of the paper "MDA: A Formal Approach to Game Design and Game Research" by Robin Hunicke, Marc LeBlanc and Robert Zubek.

### 10.2 A game is a product whose consumption is unpredictable (slide 56)

**Slide says:** "First, what is a game? A game is a like a product. Produced by the game developer/designer, consumed by the player. BUT, a key idea is that, unlike food, movies and music, their consumption is unpredictable."

```
   (designer)  --- Creates --->  [ Game ]  <--- Consumes ---  (player)
```

**In plain words.** Everyone who watches a film sees the same film. Two people who play the same game do different things and so have different experiences (this is agency, Part 6). The designer cannot write the experience directly. The designer can only build something that produces experiences when played. MDA is a way to reason about that gap.

### 10.3 From consumption to design (slides 57–58)

**Slide 57 says:** "To make the consumption better to understand, MDA breaks it into components": **Rules → System → "Fun"**.

**Slide 58 says:** "The following are the design counterparts. Which is where we can actually try to make changes and make estimation": **Mechanics → Dynamics → Aesthetics**.

```
   consumption side:    Rules     --->   System    --->   "Fun"
                          |                |                |
                          v                v                v
   design side:        MECHANICS  --->  DYNAMICS  --->  AESTHETICS
```

So mechanics are the design name for the rules, dynamics for the running system, aesthetics for the "fun".

### 10.4 ★★ The three layers (slide 59)

> **How to read this.** Read the diagram left to right for cause: mechanics cause dynamics, and dynamics cause aesthetics. First, find the mechanics: the rules you could point to in code or in a rulebook. Second, find the dynamics: what players do during play because of those rules. Third, find the aesthetics: the feeling the player gets. The designer works from the left end. The player feels from the right end. Only mechanics can be changed directly.

| Layer | Slide wording (learn this) | In plain words | Quick test |
|---|---|---|---|
| **Mechanics** | "the in-game components, i.e. data representation and algorithm" | The rules, numbers and actions the designer builds: verbs, damage values, item lists, win conditions, AI rules. | Could you find it in the code or the rulebook? |
| **Dynamics** | "run-time behavior of mechanics acting on player's input and other mechanics' output" | What actually happens during play when the mechanics react to the player and to each other: strategies, patterns, pacing, situations. | Does it only appear when somebody plays? |
| **Aesthetics** | "the desirable emotional responses evoked in the player, given the dynamics" | The feelings the designer wants the player to have. | Is it a feeling? |

The slide adds three more lines:

- "MDA believes the content of a game is its behavior, not the media"
- "Of course, the media aid in the behavior"
- "Thus, the key is to design the game system to build behavior via interaction"

**In plain words.** A game is what it *does* when played, not its pictures and sounds. Graphics and audio help, but they are not the content. So in MDA, **"aesthetics" does not mean art style or visuals.** It means emotion.

**The causal chain.** Mechanics cause dynamics. Dynamics cause aesthetics. The designer can directly change only the mechanics. Dynamics and aesthetics can only be predicted and then tested.

**Designer's view and player's view (extra, beyond the slides: this is from the MDA paper).** The designer meets the game from the mechanics side: they write rules, see what behaviour results, and hope for the right feeling. The player meets it from the aesthetics side: they first feel something, then notice the behaviour of the system, and only later understand the rules underneath.

```
   DESIGNER works from this end                    PLAYER experiences from this end
   ==========================>                     <==========================

   +-------------+          +-------------+          +--------------+
   |  MECHANICS  |  ----->  |  DYNAMICS   |  ----->  |  AESTHETICS  |
   +-------------+  cause   +-------------+  cause   +--------------+
    rules, data,             behaviour at             emotions in
    algorithms               run time                 the player
    ("Rules")                ("System")               ("Fun")

    designer can             can only be              can only be
    change this              predicted, then          predicted, then
    directly                 observed in playtests    observed in playtests
```

This is the drawing to give when a question says "explain and illustrate MDA".

**Link to slide 22.** In the "Game is HCI" diagram, Mechanics sat in the Technology circle and Dynamics sat in the overlap with Psychology. Same idea: mechanics are built, dynamics exist only in play.

### 10.5 ★ MDA on fun: the eight aesthetics (slide 60)

**Slide says:** "In the MDA paper, it breaks down fun and gameplay with more fine-grained vocabulary."

| # | Aesthetic | Slide wording | In plain words | Example game (extra, beyond the slides) |
|---|---|---|---|---|
| 1 | **Sensation** | "Game as sense-pleasure" | Pleasure from sights, sounds, touch, rhythm | Beat Saber |
| 2 | **Fantasy** | "Game as make-believe" | Pretending to be someone or somewhere else | Skyrim |
| 3 | **Narrative** | "Game as drama" | A story that unfolds | The Last of Us |
| 4 | **Challenge** | "Game as obstacle course" | Overcoming difficulty, mastering a skill | Dark Souls |
| 5 | **Fellowship** | "Game as social framework" | Being and working with other people | Among Us |
| 6 | **Discovery** | "Game as uncharted territory" | Finding new places, secrets, rules | Zelda: Breath of the Wild |
| 7 | **Expression** | "Game as self-discovery" | Creating things, showing who you are | Minecraft |
| 8 | **Submission** | "Game as pastime" | Relaxing, switching off, routine play | Candy Crush |

Memory hook: **"Some Fantastic Narrators Challenge Fellow Discoverers Expressing Submission"** (S-F-N-C-F-D-E-S).

**Why this list matters.** "Fun" is too vague to design for. "This game aims for Challenge and Fellowship" is specific enough to guide decisions. A game normally aims for several aesthetics at once.

**Extra (beyond the slides, from the MDA paper).** The paper says the list is not complete. Horror's fear and tension, for example, are not one of the eight. In an answer you may name the feeling directly ("fear, tension, vulnerability") and add the nearest listed items (Sensation, Fantasy, Challenge).

Compare with the other "fun" lists in this lecture: Natural Funativity (physical, mental, social), the hardcore's four experiences (internal, hard fun, easy fun, social), Bartle's four types. Challenge ≈ hard fun ≈ Achiever. Discovery ≈ easy fun ≈ Explorer. Fellowship ≈ social fun ≈ Socializer.

### 10.6 ★★ Backpropagate the design (slide 61)

> **How to read this.** Causes run left to right, but design runs right to left. Step 1: define the feeling you want (aesthetics). Step 2: predict the behaviour that would create that feeling (dynamics). Step 3: design the rules that create that behaviour (mechanics). Then playtest to check the chain. The arrows that point backwards in the picture mean "design backwards from here".

**Slide says:**

- "You should first define what is 'fun' in your game"
- "Then predict what kind of dynamics will generate this type of fun"
- "Then design the specific mechanics that will create such a dynamics"
- "So that the mechanics, will drive the dynamics which create the aesthetics you *aim for*"

```
           Backpropagate            Backpropagate
          .------<-------.        .------<-------.
          v               \       v               \
   +-------------+      +-------------+      +--------------+
   |  MECHANICS  | ---> |  DYNAMICS   | ---> |  AESTHETICS  |  <--- "Decide this first!"
   +-------------+      +-------------+      +--------------+
     3. design            2. predict           1. define the
     the mechanics        the dynamics            "fun"
```

**In plain words.** Causes run left to right (mechanics → dynamics → aesthetics). Design runs right to left: choose the feeling, work out what behaviour would produce it, then invent rules that produce that behaviour. Then playtest to check that the chain really holds.

**Extra (beyond the slides).** "Backpropagate" is borrowed from neural networks, where the error at the output is passed backwards to adjust the weights. Here the target feeling at the output is passed backwards to adjust the rules.

**Extra example (beyond the slides).** Target aesthetic: Fellowship (players should feel they need each other). Dynamic needed: players stay close and help each other. Mechanic: a downed player can only be revived by a teammate standing next to them.

### 10.7 ★ Case study: Zelda: Breath of the Wild (slides 62–63)

The screenshot shows Link striking an enemy with a burst of sparks and the on-screen message "Your Eightfold Blade broke!".

**Slide says:**

- "Mechanics: the player can fight enemy with weapon, the weapon will break"
- "Dynamics: the weapon may break during a fight"
- "Aesthetics: evoke intense/shock feeling in the player, creating challenge"

**In plain words.** One rule (weapons have limited durability) produces a run-time situation (your sword breaks in the middle of a fight), which produces a feeling (shock, tension, challenge).

**Going one step further (extra, beyond the slides).** The same mechanic creates more dynamics: players grab the enemy's dropped weapon, save their best weapon for strong enemies, and try unusual tools. Those dynamics feed Discovery and Expression too. Players who dislike the feeling of loss see it as a flaw. Both readings use the same M → D → A chain, which is the point of the framework.

### 10.8 ★ Case study: Flower (slides 64–66)

> **How to read this.** Read the table row by row. Each row has a candidate mechanic, the dynamic it would create, the feeling that results, and whether the feeling fits the target of calm. First, the aesthetic was set: calm. Second, each mechanic was tested against it. Third, any mechanic whose feeling worked against calm was cut. Only "control the wind" fits.

Flower is a game in which the player controls the wind and carries flower petals across a grassy landscape. The screenshot shows a trail of petals over green hills.

**Slide 65 says:**

- "Mechanics: Control the wind. Level up system? Spells? Resource management? Time limitation? High score?"
- "Dynamics: …"
- "Aesthetics: immerse, calm and relax the player in a natural landscape"

**Slide 66** shows the same text with "Level up system? Spells? Resource management? Time limitation? High score?" **struck through**, and the quote:

> "we like to make things very fun, but fun does not always help the emotion you want to deliver" — Jenova Chen from Flower

**In plain words.** The team decided the aesthetic first: calm and relaxation. Then each candidate mechanic was tested against it. Levels, spells, resources, timers and scores are all "fun" in general, but each one creates dynamics of pressure, optimising and fear of failing. Those dynamics produce stress, the opposite of the target. So they were cut, and only "control the wind" stayed.

The slide leaves Dynamics as "…". A reasonable fill-in: with only wind control, no timer and no score, the player drifts at their own pace and looks around. That behaviour is what produces calm.

| Candidate mechanic | Dynamic it would create | Feeling | Fits "calm"? |
|---|---|---|---|
| Time limit | Rushing, watching the clock | Pressure | No, cut |
| High score | Replaying to optimise, comparing | Competition | No, cut |
| Resource management | Counting, worrying about running out | Anxiety | No, cut |
| Level-up system, spells | Grinding, planning builds | Challenge | No, cut |
| Control the wind | Free drifting at your own pace | Calm, Sensation | Yes, keep |

**The lesson to carry into the exam:** a feature is not good or bad by itself. It is good if its dynamics serve the game's target aesthetic and bad if they work against it. This is exactly the reasoning the "horror game with puzzles" question wants.

**Extra example (beyond the slides).** Animal Crossing has no fail state and follows the real-world clock. A combat system would be "fun", but would break its Submission and Expression aesthetics.

### 10.9 How MDA helps a designer (summary for short questions)

1. **Vocabulary.** It replaces the vague word "fun" with named aesthetics, so a team can state its goal.
2. **Prediction.** It gives a causal chain, so you can reason "if I change this mechanic, this behaviour appears, and the player feels this".
3. **Direction.** Decide aesthetics first, then backpropagate to dynamics and mechanics.
4. **Filter.** Cut any mechanic whose dynamics do not serve the target aesthetic (Flower).
5. **Diagnosis.** When a playtest feels wrong, trace back from the feeling to the dynamic to the mechanic that causes it (see Diablo's potions in Part 11).

---

## Part 11 — ★ Solving design problems: seven methods (slides 67–86)

> **In plain words.** The lecture gives seven named ways to fix a design problem, each shown with one game. The exam gives a problem and asks which method fits and how you would use it. Learn the method and its game together.
>
> **Words in this part.** *iteration* = one try in a series of repeated tries. *constraint* = something that must not change. *parameter* = a number you can change, such as speed or health. *HP* = hit points: how much damage a character can take. *flipping* = turning something around to its opposite. *checkpoint* = a place where progress is saved. *UI* = user interface: the menus and screens. *upgrade bench* = a workbench in the world where you improve weapons. *novice* = a beginner. *pro* = an expert player. *reload* = refill a gun with bullets. *health globe* = an item dropped by enemies that heals you. *pacing* = how fast things happen in a game. *insta-kill* = a hit that kills at once.

**Slide 68 says:** "Remember, game design is about decision making. This also means that you need to solve the problem during the game design/development process. The following are the 7 known problem-solving methods that have been proposed by game designers":

| # | Method | Slide's game | One-line idea | Name it when the problem looks like |
|---|---|---|---|---|
| 1 | Quick iterations | Diablo | Try a fix, test it, throw it away if it fails, try the next. | "We do not know what will work" |
| 2 | Identify the constraints | Halo 3 | List what must not change, then change something else. | "This feature is too strong, but players love it" |
| 3 | Double or cut in half | Civilization | Change a parameter by a lot, not a little. | "A number (size, speed, HP, time) feels off" |
| 4 | Flipping the design | Shovel Knight | Reverse the rule: turn a cost into a reward. | "A rule punishes the players who most need help" |
| 5 | Solve the problem elsewhere | The Last of Us | Fix it in a different part of the game. | "A menu, tutorial or system is ignored or clumsy" |
| 6 | Solving multiple problems at once | New Super Mario Bros. Wii | Find one mechanic that fixes several problems. | "Several problems come from the same situation" |
| 7 | Study player behaviors | Gears of War | Watch what players really do, then design for it. | "Beginners and experts are affected differently" |

The last column is a study aid, not slide content.

Memory hook: **"Quickly Identify, Double, Flip, go Elsewhere, hit Many, Study"** (Q-I-D-F-E-M-S).

### 11.1 Quick iterations: Diablo (slides 69–73)

**Problem (slide 69):** "In the old Diablo game, players often keep drinking potions. Blizzard want to stop this behavior because else the enemy need to hit very hard. So, they tried many solution."

In plain words: if players can heal without limit by spamming potions, the only way to threaten them is to make enemies kill in one or two hits, which feels unfair.

| Iteration | Mechanic tried (slide text and the picture's caption) | Dynamic that appeared | Verdict on the slide |
|---|---|---|---|
| 1. Potion dilution (slide 70) | "dilute the effectiveness of the potion". Picture: each potion reduces the effect of potions for 8 seconds (100%, 75%, 50%, 25%). | Players drank even more potions. | "Doesn't work, the player just use more potions" |
| 2. Non-combat regeneration (slide 71) | "automatically healing. The player wont auto heal if sense by the enemy". Picture: in combat no healing, out of combat slow healing. | Players could not tell when they counted as "in combat". | "doesn't work because sensed by the enemy is not obvious to the player (poor feedback)" |
| 3. Defensive regeneration (slide 72) | "automatic healing if not attacked for 3 seconds" | Players ran away and waited. | "Doesn't work as the players become passive and defensive. Which is at odds with the design, we want the player to be aggressive" |
| 4. Health globes (slide 73) | "The enemy will drop health globes." Picture: monsters drop health globes at random, globes heal when picked up. | To heal you must kill and move forward. | "This removes potion spamming while the player will continue to be aggressive." |

**Design points.** (a) Nobody guessed the answer at the start; it took four cheap tries. That is "people do not have perfect imagination" in action. (b) Each failure is an MDA lesson: the mechanic produced a dynamic that fought the target aesthetic (aggressive action). (c) Iteration 2 failed for lack of **feedback** (Part 6).

**Extra example (beyond the slides).** Tuning how a jump feels: change the gravity value, play for thirty seconds, change it again, twenty times in an afternoon.

### 11.2 Identify the constraints: Halo 3 (slides 74–76)

**Problem (slide 74):** "In Halo 3, there is a problem with the sniper. Players are using it to quickly kill many faraway targets in quick succession."

**Constraints (slide 75):** "We know that we cannot change the following as they are constraints or something that must be kept":

- "Range: a sniper must be able hit faraway target"
- "Damage: a sniper must result in high damage"
- "Accuracy: a sniper must be accurate"
- "Insta-kill headshots: else it wont be fun"

**What can change (slide 76):** "So, we figure out what we do instead": shots per clip, reload speed, time to zoom, **time between shots**, no-scope head shots, maximum ammo.

"Time between shots" is in bold on the slide, and the caption on the picture reads "Changing the time between shots for the sniper rifle from 0.5 to 0.7 seconds for Halo 3". That was the fix.

```
   MUST KEEP (the weapon's identity)        FREE TO CHANGE (tuning knobs)
   ---------------------------------        ------------------------------
   range, damage, accuracy,                 shots per clip, reload speed,
   insta-kill headshots                     time to zoom, TIME BETWEEN SHOTS,
                                            no-scope headshots, maximum ammo
```

**In plain words.** First write down what makes the thing what it is. Those are off limits. The solution must come from what is left. Here the problem was "in quick succession", so the knob that controls succession (time between shots) was the right one, and a sniper rifle still feels like a sniper rifle.

**Extra example (beyond the slides).** A healer character is too strong. Keep "heals a lot" (the identity). Change the cooldown, the range or the cost instead.

### 11.3 Double or cut in half: Civilization (slides 77–78)

**Problem (slide 77):** "In the original Civilization game, there is a problem… The game pacing is very slow."

**Fix (slide 78):** "So, they cut the map in half. The game move much faster and dynamic."

- "Sid Meier: 'double it, or cut it in half'"
- "Large changes can better show you the effect of changing a parameter"

**In plain words.** When a number feels wrong, do not nudge it by 5%. A small change is hard to feel, and you waste many test rounds. Double it or halve it. A big change shows at once whether you are moving in the right direction, and you can fine-tune afterwards.

**Extra example (beyond the slides).** A boss with 1,000 HP feels a bit long. Do not test 950. Test 500. If 500 is too short, you now know the answer lies between 500 and 1,000.

### 11.4 Flipping the design: Shovel Knight (slides 79–80)

**Problem (slide 79):** "In shovel knight, the designer want to place a checkpoint. The mechanic is that 'you can skip the checkpoint to save gold'. Doesn't work because novice player who needs the checkpoint don't have enough gold to buy the checkpoint."

**Fix (slide 80):** "So, we flip the solution. Instead, by skipping a checkpoint, reward is given to the player. Pro players can skip to get more gold. Novice players can just use their checkpoints."

```
   BEFORE:  checkpoint costs gold        ->  the weak player, who needs it most, cannot pay
   AFTER :  checkpoint is free;          ->  the weak player just uses it
            giving it up PAYS gold       ->  the strong player takes the risk for a reward
```

**In plain words.** The same trade (safety against gold) is kept but turned around. A penalty on the player who needs help became a bonus for the player who wants risk.

**Extra example (beyond the slides).** World of Warcraft is often quoted for this. A penalty for playing too long ("you earn less experience when tired") was reframed as a bonus for resting ("you earn more experience when rested"). The numbers are about the same, but the feeling is opposite.

### 11.5 Solve the problem elsewhere: The Last of Us (slides 81–82)

**Problem (slide 81):** "In The Last of Us 1, there is an upgrade system through the UI. Some players didn't notice it. It also make the UI complicated. Some players keep checking for upgrade which is distracting."

**Fix (slide 82):** "Migrate the upgrade mechanic to a upgrade bench. So, the player will now focus on the gameplay and they will all notice it. Also, simply the option menu UI."

The pictures show the crafting menu (before) and the character standing at a workbench in the world with the weapon upgrade screen (after).

**In plain words.** The problem showed up in the menu, but the fix was not a better menu. The feature was moved out of the UI and into the level as a physical object. A bench in the room is hard to miss, can only be used at certain moments, and leaves the menu simpler.

**Extra example (beyond the slides).** Instead of a text tutorial, the first screen of Super Mario Bros. teaches jumping by walking a Goomba toward the player. A teaching problem is solved by level design.

### 11.6 Solving multiple problems at once: New Super Mario Bros. Wii (slides 83–84)

**Problems (slide 83):** "New Super Mario Bros. Wii is the first Super Mario game to feature multiplayer. A problem is, what to do if one of the player dies? It is boring to wait until the end of the level. Another problem is that players have different skill levels."

**Fix (slide 84):** "The solution is that a player that has died can turned into a bubble, that can be rescued by other players. Players don't need to wait until the end of the level anymore. Players can also just wait in the bubble until the part they find difficult is passed."

| Problem | How the bubble solves it |
|---|---|
| A dead player waits, bored | They float back in a bubble and rejoin when a teammate pops it |
| Players have different skill levels | A weaker player can stay in the bubble through a hard section |

**In plain words.** A good mechanic often answers more than one problem. Prefer one such mechanic over two separate patches.

**Extra example (beyond the slides).** In Mario Kart, racers at the back receive stronger items. One rule stops the leader from running away and gives beginners a chance.

### 11.7 Study player behaviors: Gears of War (slides 85–86)

**Problem (slide 85):** "In Gear of Wars, there is a reload mechanic. If reload perfectly, get bonus attack. If reload fail, the gun is jammed. Pro players can always easily reload perfectly. Novice players always miss the reloading. So, they keep getting beaten by the enemy."

**Observation and fix (slide 86):** "So, observe the players. Pro players never finished using the bullets, they reload before they went out of bullets. Novice players always use all the bullets and wait for the auto-reload. Solution: the last few bullets in the gun have extra damage."

```
   Pro    :  shoots part of the magazine -> reloads early (perfectly)  -> never reaches the last bullets
   Novice :  empties the whole magazine  -> waits for the auto-reload  -> always fires the last bullets

   Fix: the last few bullets do extra damage  ->  only novices get the help
```

**In plain words.** Watching real players showed a difference in behaviour that separates the two groups. A bonus tied to that behaviour helps only the group that needs it, and experts lose nothing.

**Extra example (beyond the slides).** The heat maps of player paths in the Zelda case study (Part 12, slides 92 and 96) are the same method with data instead of watching.

---

## Part 12 — ★ Zelda open world: a longer case study (slides 87–100)

> **In plain words.** This case study shows how the designers kept freedom while still moving the player forward. One huge lure made the world feel linear, so they used many small lures, special terrain, strong enemies and rain. Neither pull nor push is a wall, so the player still feels free.
>
> **Words in this part.** *open world* = a large world the player may explore in any order. *landmark* = a visible object that attracts the player. *lure* = something that pulls the player toward it. *heat map* = a map that shows where players spent time. *triangle rule* = triangle-shaped hills that hide and then reveal landmarks. *shrine* = a small glowing building with a short challenge. *stable* = a tent-like rest stop with a horse head on top. *Hinox* = a giant enemy in the game. *Guardian* = a large machine enemy that fires lasers. *priority* = which goal matters most to you right now. *agency* = the player's power to make choices.

The case study applies the earlier ideas to one game, The Legend of Zelda: Breath of the Wild: backpropagation from an aesthetic, the balance of agency and feedback, and several problem-solving methods.

### 12.1 The goal (slides 88–89)

**Slide 88:** "Open World? How?" over a picture of Link looking out across a huge landscape.

**Slide 89** sets up MDA with only the aesthetic filled in:

- "Mechanics: ?"
- "Dynamics: ?"
- "Aesthetics: A sense of freedom, discovery, fulfillment of curiosity, while making progress"

This is "decide this first". The rest of the case study is the search for mechanics that deliver it. Note the two halves of the aesthetic that pull against each other: **freedom** and **progress**.

### 12.2 Problem 1: too open (slide 90)

**Slide says:** "You can go anywhere, lack progress." The picture shows Link with arrows pointing in every direction, and a screenshot of Link climbing a cliff.

**In plain words.** This is the MS Paint problem from Part 6. Unlimited agency with no feedback about where to go leaves the player aimless. Freedom is satisfied; progress is not.

### 12.3 First fix: landmark towers (slides 91–92)

**Slide 91:** "Lure the player with landmark towers." A tall tower stands out on the horizon.

**Slide 92:** "But the luring is super effective. Destroys the sense of free exploration." Two speech bubbles from player figures say:

- "Stuck at a linear path, forced to follow the towers"
- "Trapped in an invisible but obvious guide rope"

The map on the slide is a heat map of where test players walked. The traces form a few thick lines that run from tower to tower. Large parts of the map are untouched.

```
   (Link) ------------------------------------------> [TOWER]
            one strong lure  =  one straight line  =  feels linear
```

**In plain words.** Now progress is satisfied but freedom is lost. One very attractive target turns an open world into a corridor, even though no wall forces the player.

### 12.4 Second fix: more, smaller landmarks (slides 93–96)

**Slide 93:** "The solution is to provide more, but smaller landmarks (lures). Each providing different short-term rewards." The four pictures are a shrine (a small glowing building), a stable (a tent with a giant horse head on top), an enemy camp shaped like a skull, and a giant enemy (a Hinox).

**Slide 94:** "It provide a sense of exploration while pushing the players to make progress." The diagram shows Link, many small landmarks, arrows criss-crossing between them, and all paths ending at the tower.

```
              .---> [skull camp] ----> [shrine] -----.
             /            \                 \         \
   (Link) --<              \                 v         >---> [TOWER]
             \              v             [stable] ---/
              '---> [shrine] ---> [giant enemy] -----'

   many small lures  =  many possible routes  =  feels free, still moves forward
```

**Slide 95, "Priority":** "Player can change their priority (landmark to go to) based on their current needs. Which provides just enough **agency** and feedback." The two pictures show the same set of landmark silhouettes (tower, skull camp, horse-head stable, a wavy plume, a shrine, a big mountain-like structure and others) lined up along a bar from "High" to "Low", in a different order each time.

**In plain words.** Which landmark matters most depends on the player's state. For example, a player who is short of supplies may head for a stable, and a player who wants a fight may head for the skull camp. The player chooses, so the route is their own decision (agency), and every landmark pays out something (feedback).

**Slide 96:** "The height map difference, after the introduction of more landmarks." Two heat maps side by side. Before: a few thick lines. After: traces spread across the whole map. (The slide text says "height map"; the pictures are heat maps of player paths.) This is the evidence that the fix worked.

### 12.5 Terrain: the triangle rule (slide 97)

**Slide says:** "The terrain follows a 'Triangle rule' to not overwhelm the player. While different viewing angle or height will continuously reveal new landmarks."

The diagram shows many blue triangles of different sizes, with landmarks (the skull camp, a shrine, the tower) half hidden behind them.

```
                              /\
                 /\          /  \     [tower]
                /  \        /    \      |
       /\      /    \  [A] /      \ [B] |
      /  \    /      \    /        \    |
  ___/____\__/________\__/__________\___|____
   you ->

  Standing here, A and B are hidden behind the triangles.
  Walk around a triangle, or climb it  ->  A and B come into view.
```

**In plain words.** Hills and mountains are shaped like triangles. A triangle blocks the view, so the player sees only a few landmarks at a time and is not overwhelmed. It also gives a choice (go around or climb over), and each choice reveals something new. So the terrain itself hands out discoveries at a steady rate.

### 12.6 Pushing the player away: powerful enemies and weather (slides 98–100)

**Slide 98, "Powerful enemy":** "To scare the player away." The picture is a Guardian (a large spider-like machine) firing a laser.

**Slides 99–100, "Weather":** "In this game, it rains all the time, which will make climbing impossible." "When it rains, it is difficult to climb through. Force the player to consider different routes." The pictures show Link on a steep slope in heavy rain.

**In plain words.** Landmarks pull. Strong enemies and rain push. Neither is a wall. The player may still fight the Guardian or wait for the rain to stop. So the world steers without removing freedom.

### 12.7 The finished MDA table for the open world

The slides leave Mechanics and Dynamics as "?". Filled in from slides 90–100:

| Layer | Content |
|---|---|
| **Mechanics** | Climb almost anything; towers; many small landmarks, each with its own short-term reward; triangle-shaped terrain; powerful enemies placed in some areas; rain makes surfaces slippery |
| **Dynamics** | The player spots a landmark and heads for it, sees another on the way, and changes priority according to current needs; goes around or over hills and keeps finding new things; avoids or challenges dangerous areas; changes route when it rains |
| **Aesthetics** | "A sense of freedom, discovery, fulfillment of curiosity, while making progress" |

**Three kinds of soft guidance to remember:** **pull** (landmarks), **hide and reveal** (triangle rule), **push** (powerful enemies, weather).

**Methods you can name for this case (a reading of the slides, not slide text).** Quick iterations (towers first, then many landmarks). Study player behaviors (the heat maps). Identify the constraints (freedom had to be kept, so the lures were changed and no walls were added).

**Extra examples (beyond the slides).** In Journey, a glowing mountain is visible from almost everywhere and acts as the single lure of a short, linear game. In Elden Ring, golden rays from resting points suggest a direction, and bosses that are too strong at first push the player to explore elsewhere and come back later.

---

## Part 13 — References (slides 101–102, low priority)

> **In plain words.** This part lists books and talks for further reading. Two books are the source of terms used earlier: "lenses" and the ten player types. It is low priority for the exam.
>
> **Words in this part.** *GDC* = Game Developers Conference, a yearly event with talks. *reference* = a book or talk you can read for more. *lenses* = viewpoints for judging a design. *playcentric* = focused on what the player experiences.

- *The Art of Game Design: A Book of Lenses* by Jesse Schell (source of the word "lenses").
- *Game Design Workshop: A Playcentric Approach to Creating Innovative Games* by Tracy Fullerton (source of the ten player types on slide 16).
- A video marked "Must watch!" with the title "How to be a game designer".
- A GDC talk on game design documentation, marked "Good watch!", with the warning "some of the points could be outdated already".

---

## Part 14 — Lab W5: Unreal level prototyping (blockout / greyboxing)

> **In plain words.** The lab builds a level from plain boxes first, then adds models, light and polish. This tests the layout cheaply before art is made. The exam may ask what level prototyping is and why it helps.
>
> **Words in this part.** *Unreal* = a game engine, a tool for making games. *level* = one playable area of a game. *blockout / greybox* = a level built from plain boxes. *prototype pass* = the first stage: boxes only. *meshing pass* = the stage where real models replace boxes. *lighting pass* = the stage where lights and fog are added. *polish pass* = the final stage of materials and details. *mesh* = a 3D shape made of connected points. *Actor* = anything placed in a level. *Pawn* = an Actor that a player or AI can control. *Controller* = the brain that drives a Pawn. *GameMode* = the rules of the level. *Blueprint* = Unreal's visual scripting asset. *sublevel* = a smaller level loaded inside a main level. *streaming* = loading part of a level while the game runs. *emissive* = a material that glows.

### 14.1 What level prototyping is and why (lab pages 9–10)

**Lab says:** "Why do we need to prototype? We need a rough design of the level first, then create art assets that populate this rough picture."

The lab shows the same room at four stages:

```
  Prototype Pass  --->  Meshing Pass  --->  Lighting Pass  --->  Polish Pass
  plain boxes,          real models         lights, fog,         final materials,
  checker texture       replace the boxes   exposure             effects, details
```

**In plain words.** A prototype pass builds the level from plain boxes with no art. The industry also calls this a **blockout** or **greybox** (extra, beyond the lab: these names are not in the lab file). The aim is to test layout, scale, routes and sight lines by actually walking through the level. Boxes take minutes to change; finished art takes days. This is the lecture's "people do not have perfect imagination, we make design decisions based on the prototype" applied to levels. In the terms of slide 38, a blockout is a **digital** prototype.

### 14.2 How the lab builds the blockout (lab pages 11–24)

| Step in the lab | Purpose |
|---|---|
| Place a mannequin (a Skeletal Mesh) in the scene "as a size reference" | Keeps doors, stairs and rooms at human scale |
| Create a new level with the **Basic** template | A clean starting scene |
| Switch from Selection Mode to **Modeling Mode**, choose **CubeGrid** | The box-building tool |
| Select an area, then **Push (hotkey Q)** and **Pull (hotkey E)** | Dig into or raise blocks on a grid |
| Select corners and extrude (the lab calls it "Control Mode") | Makes slopes and ramps |
| **Grid Power** | Changes the size of the blocks |
| Other primitives "like stairs" | Ready-made prototype shapes |
| Use CubeGrid with nothing selected in the Outliner | Creates a new StaticMeshActor (a separate room or a prop such as a table) |

### 14.3 Unreal terms the lab introduces (lab pages 4–8)

> **How to read this.** Read the class diagram from top to bottom. Each lower item is a more special kind of the one above it. Everything is an Object. An Actor is an Object that you can place in a level. A Pawn is an Actor that someone can control. A Character is a Pawn that walks like a person. A Controller is the brain, human or AI, that drives a Pawn. A GameMode holds the rules of the level.

| Term | Lab wording | In plain words |
|---|---|---|
| Object | "Everything is an Object" | The base class of everything in Unreal |
| **Actor** | "Actor is any object that can be interacted with" | Anything placed in a level |
| **Pawn** | "Pawn is an Actor that can be controlled by the player or AI" | A controllable body |
| Character | (in the class diagram, under Pawn) | A Pawn that walks like a person |
| Controller | (in the class diagram: PlayerController, AIController) | The "brain" that drives a Pawn: a human or AI |
| **GameMode** | "a GameMode, which governs the rule of the game" | The rules of the level, including which Pawn the player starts as |
| Blueprint | (used for BP_ThirdPersonGameMode, RoomDoor) | Unreal's visual scripting asset |
| Skeletal Mesh | "Skeletal Mesh Asset" | A mesh with bones, used for animated characters |

The class diagram on lab page 5:

```
                     Object
                   /        \
               Actor        Actor Component
             /   |   \             |
         Pawn GameMode Controller  Scene Component
          |             /      \
      Character  PlayerController  AIController
```

The lab's example of GameMode: "To change the starting character, is to change the 'rules'." You open the Default GameMode in Project Settings, find its **Default Pawn Class**, and change that character's Skeletal Mesh. Remember to **Compile** the Blueprint.

### 14.4 Sublevels and lighting (lab pages 25–58, lower priority)

- **Levels and sublevels, "for optimization".** The lab asks "Why so many games have these kind of cinematics?" over pictures of a character squeezing slowly through a narrow gap. The answer: the slow passage hides loading. While the player squeezes through, the next area is loaded and the previous one is unloaded.
- In the lab, a **Persistent Level** holds sublevels (LeftRoom, RightRoom). A Blueprint door with Box Collisions calls **LoadStreamLevel** and **UnloadStreamLevel** on **OnComponentBeginOverlap**. A **Level Streaming Volume** is the alternative.
- **Lighting pass.** A roof blocks light; a **Directional Light** acts as the sun; **ExponentialHeightFog** with **Volumetric Fog** gives god rays; a **RectLight** is an area light; a **PostProcessVolume** sets **Exposure Compensation**, and a bounded volume makes exposure change when the player leaves the dungeon.
- **Emissive material.** A glowing material whose colour value "can go outside 1". The lab warns: "Emissive material, in general, should not be used as a main source of lighting", because a small emissive object gives visible artefacts. The fix is to add a point light of the same colour at the object.

---

## How this gets examined

### Past question A (5 marks): "In your own words, explain what the MDA framework is in the context of game design."

**How to score it.** Five marks, so give five clear points: what it is, why it is needed, and one point per layer. Add the diagram and a one-line example. Do not copy the slide definitions word for word; the question says "in your own words".

**Model answer.**

MDA stands for Mechanics, Dynamics and Aesthetics. It is a formal framework, proposed by game researchers and designers, for analysing and designing games.

It starts from the idea that a game is a product made by the designer and consumed by the player, but its consumption is unpredictable. A film plays the same way for everyone, while a game turns out differently for each player because of their choices. To reason about this, MDA splits a game into three layers, each causing the next.

1. **Mechanics** are what the designer builds: the rules, data and algorithms. Examples are the actions a player can take, damage values and win conditions.
2. **Dynamics** are the behaviour that appears at run time when the mechanics react to the player's input and to each other. Examples are the strategies and situations that come up during play.
3. **Aesthetics** are the emotional responses the game is meant to evoke in the player, such as challenge, discovery or fellowship. It does not mean graphics.

```
   designer's view --->                          <--- player's view
   +-----------+        +----------+        +------------+
   | Mechanics | -----> | Dynamics | -----> | Aesthetics |
   +-----------+        +----------+        +------------+
     rules                behaviour           feelings
          <---- design backwards: decide aesthetics first ----
```

The designer can only change the mechanics directly, while the player feels the aesthetics first. So MDA tells the designer to decide the target feeling first, then predict the dynamics that would create it, then design mechanics that produce those dynamics.

Example: in Zelda: Breath of the Wild, weapons have durability (mechanic), so a weapon may break in the middle of a fight (dynamic), which gives the player shock and a sense of challenge (aesthetic).

### Past question B (1 mark): "Explain what MDA is and how it can help with game design."

**Model answer (two sentences are enough).**

MDA (Mechanics, Dynamics, Aesthetics) is a framework that splits a game into its rules, the run-time behaviour those rules produce, and the emotions that behaviour evokes in the player. It helps design because the designer can fix the target emotion first and work backwards to choose, or remove, mechanics according to whether their dynamics produce that emotion.

### Past question C (5 marks): "A horror game where monsters always chase you has puzzle elements (search a room for objects, combine objects to solve a puzzle). Explain from the MDA framework why a puzzle element is good or bad."

**How to score it.** State the target aesthetic first. Then run the puzzle through M → D → A. Either verdict can earn the marks if the chain is clear. The safest answer shows both chains and then commits to one.

**Model answer.**

*Target aesthetic.* A horror chase game aims to make the player feel fear, tension and vulnerability (in MDA's vocabulary, mainly Sensation and Challenge, inside a horror Fantasy). By MDA, the puzzle is good only if the dynamics it creates lead to these feelings.

*Mechanics in question.* (1) Monsters always chase the player. (2) The player must search a room for objects and combine them to solve a puzzle.

*Why it can be good.*

- Dynamics: searching and combining take time and attention. The player has to stop running and stay in a dangerous room. Attention is split between the puzzle and the monster. Every extra second of searching is a risk, so the player keeps deciding "one more drawer, or run now?". Solving the puzzle opens the way forward, so the chase has a goal and the pace varies.
- Aesthetics: the player feels exposed while busy, so tension and dread rise. Solving under pressure gives relief and achievement. These support the target aesthetic.

*Why it can be bad.*

- Dynamics: a combine-objects puzzle needs calm thinking, but a monster that *always* chases gives none. The player is interrupted again and again, dies, and repeats the same search. Or the player learns to lead the monster in circles to buy time. The monster is seen so often that it becomes a routine obstacle.
- Aesthetics: frustration and annoyance replace fear. Familiarity removes the horror, and the pace is broken. A puzzle is "fun" for the mind, but, as Flower's designer said, fun does not always help the emotion you want to deliver.

*Conclusion.* The puzzle is good when its dynamics add pressure and bad when they interrupt thinking. As described, with monsters that always chase, a long search-and-combine puzzle is more likely to be bad. I would keep the puzzle but design it backwards from fear: make each puzzle short and readable at a glance, keep the game running while the player combines objects, let searching make noise that draws the monster, and give brief hiding places. Then the dynamic becomes "solve under threat", which strengthens the horror instead of fighting it.

```
   puzzle + constant chase
        |
        +--> short, simple, real-time puzzle --> "solve under threat" --> more tension  (GOOD)
        |
        +--> long, thinking-heavy puzzle     --> interrupted, repeated --> frustration   (BAD)
```

### ★ Reusable template for "analyse this game design" (10 marks in 2025-26)

> **How to read this.** Work through the seven rows in order: Who, Why, Aim, Mechanics, Dynamics, Check, Fix. Each row has a sentence frame. Copy the frame and replace each "..." with a fact about the game in the picture. First say who the game is for. Then say what need and fun it gives. Then name the target feelings. Then describe the rules, then the behaviour. Last, judge the design and give one fix that names one of the seven methods.

Use these seven steps in order. Write one or two sentences for each. Point to something specific in the picture or description at every step.

| Step | What to write | Lecture concept | Sentence frame |
|---|---|---|---|
| 1. Who | Genre and target audience | Hardcore vs casual; Bartle; Fullerton | "This is a … game aimed at … players. It mainly serves the … type because …" |
| 2. Why | The need and the fun it offers | Maslow; physical / mental / social fun | "It fulfils the need for … and offers … fun through …" |
| 3. Aim | The target aesthetics (two or three of the eight) | MDA aesthetics | "Its target aesthetics are … and …" |
| 4. Mechanics | The core verbs and key rules | Verbs; MDA mechanics | "The player can …, …, …. The key rule is …" |
| 5. Dynamics | The behaviour those rules produce in play | MDA dynamics | "Because of this, players tend to …" |
| 6. Check | Do the dynamics deliver the aim? Is there meaningful choice and feedback at each time scale? | Agency, value structure, feedback | "This gives the player … (agency). Feedback is given within seconds by …, within minutes by …, over hours by …" |
| 7. Judge and fix | One strength, one weakness, one fix that names a method | Seven methods | "A weakness is …. Using '…', I would …. Overall the design succeeds / fails because …" |

Memory hook: **Who, Why, Aim, Mechanics, Dynamics, Check, Fix**.

A rough split for a 10-mark answer: steps 1–3 about 3 marks, steps 4–6 about 5 marks, step 7 about 2 marks. If the question names one framework ("use MDA"), spend most of the answer on steps 3–5 and 7.

**Be specific.** The examiner rejects generic answers (in the screenshot question of 2025-26, answers like "C# coding" earned nothing). "The game has good mechanics" is generic. "The safe zone shrinks every few minutes, which forces hidden players to move" is specific.

### Example bank: every game on the slides and the design point it illustrates

If an exam screenshot shows one of these games, or a game like it, start from the matching point.

| Game on the slides | Slide | Design point |
|---|---|---|
| Monster Hunter | 6, 11 | Hunting "in modern guise"; multipurpose fun (physical + social + mental) |
| Basketball game, Mario tennis | 8 | Physical fun |
| Civilization VI, Monument Valley | 9 | Mental fun: reasoning and pattern matching |
| MMORPG raid | 10 | Social fun; Belonging-Love need |
| Ghost of Tsushima | 14 | Hardcore players have a higher threshold for frustration |
| 跑 Online (racing) | 17 | Killer / Competitor player type |
| The Sims 4 | 18 | Artist, Craftsman, Storyteller, Director types |
| Planet Coaster | 19 | Artist, Craftsman, Performer types |
| Quarantine Zone | 20 | Which needs a game fulfils (Safety, Self-Esteem) |
| Sonic and Mario: film vs game | 24–25 | Linear entertainment vs agency |
| Chess | 26 | Possibility space drawn by rules |
| MS Paint | 29–30 | Huge agency but no feedback, so not a game |
| SimCity (and SimCopter) | 35 | Unintended exploration: follow what turns out to be fun |
| Checkers | 39 | Verbs: three verbs make a whole game |
| Super Mario 64, Mario's moves | 40 | One verb with many actions; mixing verbs |
| Zelda artwork; Zelda 1 planning sheets | 42–43 | Concept art; documentation as drawings |
| GTA 1 ("Race'n'Chase"), The Sims documents | 45–46 | Design bible |
| Spore wiki, The Simpsons Game mind map | 48 | Design wiki |
| "World of DHack", "Trader 3" | 50–51 | One-page design: art mixed with descriptions |
| Zelda BOTW, weapon breaking | 62–63 | Full MDA chain |
| Flower | 64–66 | Cut "fun" mechanics that fight the target aesthetic |
| Diablo, Halo 3, Civilization, Shovel Knight, The Last of Us, New Super Mario Bros. Wii, Gears of War | 69–86 | The seven problem-solving methods, in that order (table at the start of Part 11) |
| Zelda BOTW open world | 87–100 | Guiding without forcing: landmarks, triangle rule, enemies, weather |

### Practice analysis 1: the shrinking zone in a battle royale

**Question.** A screenshot from a battle royale game (such as Fortnite or PUBG) shows a map with a circle marked on it, a damaging zone closing in from outside, "37 players left", and your character holding a rifle. Analyse the design of the shrinking zone. What problem does it solve?

**Model answer.**

*Who and aim.* A competitive shooter for players who enjoy beating others (Bartle's Killer, Fullerton's Competitor). Target aesthetics: Challenge and Sensation (tension), with Fellowship in squad modes. Winning against about a hundred players feeds Self-Esteem.

*Mechanics.* About a hundred players land on one large map. Weapons are picked up from the ground. Each player has one life. A safe zone shrinks in stages, and players outside it take damage. The last player or team alive wins. Verbs: move, loot, shoot, hide.

*Dynamics.* With one life on a large map, the safest behaviour would be to hide and wait. The zone makes that impossible: at intervals every player must move toward the circle. The playable area per player gets smaller, so meetings become more frequent. Each match gets a shape: quiet looting, forced movement and fights, then a crowded final circle. Match length is bounded.

*Aesthetics and check.* Tension rises steadily and peaks at the end, which is the target feeling. Agency is kept, because the zone says where to go, not how to play. Feedback exists at every scale: hit markers within seconds, the "players left" counter and the zone timer within minutes, the final placement at the end.

*What problem it solves.* It is "solving multiple problems at once". One mechanic fixes hiding, slow pacing, unbounded match length and the lack of a climax.

*Weakness and fix.* The zone's position is random, so a player can lose through bad luck, which feels unfair. Using "identify the constraints": the shrinking must stay, since it is the genre's identity. What can change is the warning time, the speed of the early stages and how early the next circle is shown.

### Practice analysis 2: why Minecraft appeals to so many kinds of player

**Question.** Using at least two concepts from the Game Design Process lecture, explain why Minecraft's survival mode appeals to a very wide audience.

**Model answer.**

*Verbs.* There are few: move, mine (break a block), place a block, craft, fight. Mixing them gives a huge range of actions. Mine + place lets the player build any structure. So the game is easy to learn and still deep.

*Agency with rules and feedback.* The possibility space is enormous, like MS Paint. Unlike MS Paint, survival mode adds a value structure: hunger, health, monsters that appear in the dark, and tools that need better materials. Feedback comes at every time scale. Short-term: a block breaks with a sound and drops an item. Mid-term: a shelter is finished before the first night, or a better pickaxe is crafted. Long-term: reaching new dimensions, defeating the Ender Dragon, finishing a large build.

*Needs (Maslow).* The game simulates the basic needs (food, a safe shelter), so meeting them feels rewarding. Multiplayer servers give Belonging. Rare equipment and big builds give Self-Esteem. Free building gives Self-Actualization. One game touches every layer of the pyramid.

*Player types.* Explorers get an endless generated world and caves. Achievers get the tool tiers (wood, stone, iron, diamond) and advancements. Socializers get shared servers. Killers get player-versus-player servers. Fullerton's Artist and Craftsman build houses and machines, and the Collector gathers every block type. Few games serve this many types at once.

*Aesthetics.* Discovery and Expression first, then Challenge, Fellowship and Submission (relaxed mining).

*Weakness and fix.* A new player gets little direction at the start, so the long-term goal is unclear (weak long-term feedback). "Solve the problem elsewhere": instead of tutorial text, guide through the game's own systems, such as an advancement list and a recipe book that suggest the next goal.

### Practice analysis 3: Among Us, and a proposed respawn

**Question.** Analyse Among Us with the MDA framework. A team member proposes that killed players respawn after 30 seconds "so nobody is bored". Is that good or bad?

**Model answer.**

*Target aesthetics.* Fellowship (the game exists for talking, accusing and laughing together) and Challenge (deducing and deceiving), with strong tension. In Natural Funativity terms it is mostly social and mental fun. It suits Socializers, and Killers when playing the impostor.

*Mechanics.* Most players are crewmates and a few are impostors, with roles hidden. Crewmates complete tasks around the map. Impostors can kill (with a cooldown), sabotage and travel through vents. A player who finds a body can report it, which starts a meeting where everyone discusses and votes to eject someone. Dead players become ghosts who can still do tasks but cannot talk to the living.

*Dynamics.* Tasks force crewmates to split up and stand still, which gives impostors chances. Information is partial, so players watch each other, travel in pairs, build alibis, lie and accuse. The meeting is the centre of the game. Ghosts stay involved through tasks.

*Aesthetics.* Suspicion, tension and betrayal, then laughter: the target feelings.

*The respawn.* Mechanic: a killed player returns after 30 seconds. Dynamics: the victim comes back and can say who killed them, so hidden information disappears. Kills no longer reduce the crew, so the impostor cannot win by killing. Being alone stops being dangerous. Aesthetics: the tension and the deduction both collapse. Verdict: bad. It is a "fun" feature that works against the target emotion, like a score counter in Flower.

*Better fix.* The real problem is "dead players are bored". "Solve the problem elsewhere": give ghosts more to do (extra tasks or ghost-only abilities) without returning them to the discussion. This keeps the constraint that death must matter.

### Screenshot questions in general

The 2025-26 paper showed a screenshot and asked for four specific techniques the game probably uses and where. That question is mainly about technical methods from the other lectures (rendering, animation, procedural generation, shaders). The habit trained in this lecture still applies: name the technique or concept, then point to the exact place in the picture that shows it.

---

## Common mistakes

1. **Reading "aesthetics" as graphics.** In MDA, aesthetics are the player's emotional responses. Art style is "media", which only aids the behaviour (slide 59).
2. **Mixing up mechanics and dynamics.** "Weapons have durability" is a mechanic (it is in the rules). "My sword broke mid-fight, so I grabbed the enemy's club" is a dynamic (it happens only in play).
3. **Explaining MDA only from left to right.** The marks for "how it helps" come from the reverse direction: decide aesthetics first, then backpropagate.
4. **Calling a feature good because it is "fun".** Judge it against the game's target aesthetic. Flower cut levels, spells, timers and scores because they fought calm.
5. **A "good or bad" answer with no verdict.** Show both chains, then commit to one and say what you would change.
6. **"More agency is always better."** No rules means no value structure. No feedback means MS Paint.
7. **Bartle's axes the wrong way round.** Killers act on players. Achievers act on the world. Socializers interact with players. Explorers interact with the world.
8. **Mixing the two player-type lists.** Bartle has 4. Fullerton has 10 and says the list is "not exhaustive". Both lists contain an Explorer and an Achiever.
9. **Maslow's groups.** Only Physiological and Safety are "basic needs". Belonging-Love and Self-Esteem are "psychological needs". Self-Actualization is "self-fulfillment".
10. **Heavy users.** They are the minority by head count and the majority by sales, not the majority of players.
11. **Prototype types reversed.** Throwaway is for gameplay. Evolutionary is for technical work.
12. **Wiki vs one-page.** A wiki "hides design relationships". A one-page design "highlights relationships".
13. **Wrong game for a method.** Halo 3 is constraints, not halving. Civilization is halving. Shovel Knight is flipping. The Last of Us is solving elsewhere.
14. **Diablo's order.** Dilution, non-combat regeneration, 3-second regeneration, health globes. The third failed because players became passive, not because of poor feedback (that was the second).
15. **Zelda's towers.** The towers were not too weak. They were "super effective", which made the world feel linear. The fix added more, smaller landmarks; it did not remove guidance.
16. **Slide categories that surprise.** Exploration is listed under physical fun. Storytelling is listed under social fun. Gathering has both a physical and a mental aspect.
17. **Generic analysis.** Every claim should point to a named mechanic or a visible feature of the screenshot.

---

## Check yourself

### Questions

**MCQ**

1. In the MDA framework, "the weapon may break during a fight" is an example of:
   (a) a mechanic (b) a dynamic (c) an aesthetic (d) a verb
2. According to the "backpropagate the design" slide, what should a designer decide first?
   (a) mechanics (b) dynamics (c) aesthetics (d) the art style
3. "Game as uncharted territory" describes which aesthetic?
   (a) Fantasy (b) Discovery (c) Expression (d) Submission
4. In Bartle's diagram, the player type that **acts on the world** is the:
   (a) Killer (b) Socializer (c) Explorer (d) Achiever
5. According to the slides, MS Paint is not a fun game mainly because:
   (a) it has too few possibilities (b) it has no graphics (c) it lacks feedback (d) it has too many rules
6. Which is listed as a CON of a game design wiki?
   (a) People do not read them (b) Hides design relationships (c) Does not scale up (d) Unclear structure
7. Sid Meier's advice, used on the original Civilization, was to:
   (a) identify the constraints (b) flip the design (c) double it or cut it in half (d) study player behaviors
8. In Halo 3 the sniper rifle was fixed by changing:
   (a) its damage (b) its range (c) the time between shots (d) insta-kill headshots
9. A throwaway prototype is said to be most useful for:
   (a) gameplay (b) technical work (c) marketing (d) final art
10. On the Maslow slide, a sandbox game is suggested to serve:
    (a) Safety (b) Belonging-Love (c) Self-Esteem (d) Self-Actualization

**Short answer**

11. State the central claim of Natural Funativity Theory, name its three fun categories, and give the three labels on the Monster Hunter screenshot.
12. Give the slide's three time scales of feedback with its example for each.
13. Explain the sentence "MDA believes the content of a game is its behavior, not the media."
14. In the Diablo example, why did "automatic healing if not attacked for 3 seconds" fail?
15. In the Zelda open-world case, what went wrong with landmark towers, and what was the solution?
16. Name the four passes of level creation from Lab W5 and define Actor, Pawn and GameMode.

**Calculation**

17. A game has 40,000 potential players. (a) By the slide's "square root of a group" statement, about how many players produce 50% of the result? (b) By the 80/20 rule, how many players produce 80% of the sales?

**Method matching**

18. Name the problem-solving method in each case.
    (a) Players ignore a skill-tree menu, so the designer places skill shrines inside the levels.
    (b) A stamina cost that punishes beginners for sprinting is replaced by a speed bonus for players who walk for a while first.
    (c) A designer watches recordings and sees that beginners never use the dodge button, then makes the first hit on a beginner slow down time.

**Analysis**

19. A relaxing farming game aims for a calm, cosy feeling. A team member wants to add a strict countdown timer to each day, with a "game over" if the daily target is missed. Use MDA to judge the idea in four or five sentences.
20. A kart racing game for families gives stronger items to racers in the back positions. Use MDA to give one benefit and one risk, then a verdict for this audience.

### Answers

1. **(b).** It happens at run time when the durability rule meets a fight. The rule "weapons break" is the mechanic; the shock is the aesthetic.
2. **(c).** "Decide this first!" points at Aesthetics on slide 61.
3. **(b) Discovery.** Fantasy is "make-believe", Expression is "self-discovery", Submission is "pastime".
4. **(d) Achiever.** Top-right cell: acting, world.
5. **(c).** "The possibility space is super large, but only small subspaces provide feedback (reward). It lacks feedback."
6. **(b).** (a) and (c) are cons of the design bible. (d) is a con of the one-page design.
7. **(c).** The map was cut in half and the game "move much faster and dynamic".
8. **(c).** Damage, range, accuracy and insta-kill headshots were the constraints. Time between shots went from 0.5 to 0.7 seconds.
9. **(a).** "Throwaway is useful for gameplay; evolutionary is useful for technical."
10. **(d).** MMORPG → Belonging-Love, Strategy → Self-Esteem, Sandbox → Self-Actualization.
11. "All fun derives from practicing survival and social skills." Categories: physical, mental, social. Labels: the party list is "social", the attack is "physical", the armour sets are "mental + social?".
12. Short-term: "I can move the character". Mid-term: "My character survives". Long-term: "I beat the boss". (The picture's loops are 10 sec, 10 min, 1 hr, 10 hrs.)
13. A game is defined by what it does when played, that is, the behaviour that emerges from interaction, and not by its graphics, sound or text. Media help the behaviour but are not the content. So the designer's main job is to design a system that produces the right behaviour, and "aesthetics" means emotion, not visuals.
14. "The players become passive and defensive", running away and waiting to heal, "which is at odds with the design, we want the player to be aggressive". The mechanic created a dynamic that fought the target aesthetic.
15. The towers were "super effective" lures. Players walked from tower to tower in straight lines and felt "stuck at a linear path" and "trapped in an invisible but obvious guide rope", which destroyed the sense of free exploration. Solution: "provide more, but smaller landmarks", each with a different short-term reward, so players set their own priority. This gave "just enough agency and feedback", and the heat map of player paths spread over the whole map.
16. Prototype pass → meshing pass → lighting pass → polish pass. Actor: "any object that can be interacted with" (anything placed in a level). Pawn: "an Actor that can be controlled by the player or AI". GameMode: "governs the rule of the game", for example which Pawn the player starts as.
17. (a) √40,000 = 200 players. (b) 20% × 40,000 = 8,000 players.
18. (a) Solve the problem elsewhere (like The Last of Us upgrade bench). (b) Flipping the design (a penalty turned into a reward, like Shovel Knight's checkpoint). (c) Study player behaviors (like Gears of War's last bullets).
19. Target aesthetic: calm (Submission, Sensation). Mechanic: a countdown with a fail state. Dynamics: players rush, plan the most efficient route, watch the clock and replay failed days. Aesthetics: pressure and anxiety, the opposite of the target. Verdict: bad for this game, for the same reason Flower removed time limits and scores: "fun does not always help the emotion you want to deliver". If some structure is wanted, use soft goals with no fail state.
20. Mechanic: item strength depends on race position. Dynamics: racers at the back catch up, the lead changes often, and nobody is out of the race until the end. Benefit: mixed-skill groups stay together, which supports Fellowship and excitement, the target for families. Risk: a skilled player in first place can lose to a lucky item, which weakens Challenge and feels unfair to competitive players. Verdict: good for a family audience, because the target aesthetic is Fellowship and not pure Challenge. A ranked mode for competitive players could limit the strongest items.


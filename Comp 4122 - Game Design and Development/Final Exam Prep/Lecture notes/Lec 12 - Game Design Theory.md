# Lec 12 — Game Design Theory

> **Built from:** all 66 slides of "Lecture 12 - Game Design Theory.pdf" (text and pictures), plus the MDA slides (54–66) and the Zelda case study (87–100) of "Lecture 4 - Game Design Process.pdf", because the MDA framework is examined but is **not** in the Lecture 12 slides.
> **Exam weight:** high. Game design analysis was a 10-mark long question in 2025-26 (explain MDA, 5 marks; argue with MDA whether a puzzle is good or bad in a horror chase game, 5 marks) and appeared in 2023-24 (MDA, 1 mark; name four techniques in a screenshot). The theories in this lecture are the arguments you use inside those answers, and the small facts feed the MCQ section.

---

## Easy lesson — read this first

> **How to use this note.** Read this easy lesson first (about 20 to 30 minutes). It explains the whole lecture in simple words. Then read the detailed Parts below it. If a word is new, look it up in `0b - Glossary.md`. If the maths is new, read `0a - Basics From Zero.md` first.

### 1. The big picture

A film plays the same way for everyone. A game changes with every player, because each player presses different buttons. So a designer cannot write the player's feelings directly. The designer writes rules and hopes they make the right feelings.

This lecture gives the designer **theories about people**. Each theory says how people think, feel and choose. You use it to explain why a design works or fails, and how to fix it. Think of a doctor who knows how the body works and so can say why you are ill. A designer knows how the mind works.

The exam asks you to explain a theory in your own words and apply it to a game, often one in a picture.

```
  people theories (loss aversion, flow, memory, choices ...)  --> the reasons
  MDA: Mechanics -> Dynamics -> Aesthetics                    --> the frame
  GEQ survey                                                  --> the check
```

### 2. What you need before you start

- No maths is needed for this lecture. The only calculation is the **expected value** (the average result of a choice). Idea 4 explains it with small numbers.
- For game words such as "engine" and "frame", section 1 of `0a - Basics From Zero.md` is optional.

### 3. The ideas, one at a time

**Idea 1: Measure the player's experience with a survey**

"Is this game good?" is an opinion. A designer needs a way to measure it. The official word is **GEQ (Game Experience Questionnaire)**. It is a standard survey. Players rate statements such as "I felt bored" from 0 (not at all) to 4 (extremely).

It has four modules. Remember **C-S-P-I**: **Core** (how you felt while playing), **Social Presence** (feelings toward other players), **Post-game** (how you felt after you stopped), and **In-game** (14 items copied from the core module). Only the In-game module is answered **during** play, at intervals. The others come after play.

Tiny example *(extra, from the note)*: 20 players try each version of a horror level. More "I felt challenged" with no rise in "I felt frustrated" means the change works.

In the exam: "How would you check the change is better?" Answer: run a playtest and use the GEQ.
Full detail: Part 1 below.

**Idea 2: Cognitive dissonance, the bad feeling when actions and beliefs clash**

Daily example: you believe "smoking is unhealthy", but you smoke. This feels uncomfortable. The official word is **cognitive dissonance**. It is an uncomfortable mental state when your beliefs and your actions do not match. People want the bad feeling to stop, so they do one of three things:

1. Change the **behaviour** ("I stopped smoking").
2. Change the **belief** ("the research is not conclusive").
3. **Rationalise** ("it is only a few a day"). This means you change how you see your action.

Game example *(extra)*: the game rewards stealing from villagers. The player stops, or says "they are only NPCs" (characters the computer controls), or says "I need the gold to save the world".

In the exam: "Name the three ways to reduce cognitive dissonance."
Full detail: Part 2 below.

**Idea 3: Ludonarrative dissonance, when the story and the gameplay disagree**

A game tells its story in two ways: through cutscenes (short films inside the game) and dialogue (**narrative**), and through what you do with the controller (**ludic**, from a Latin word for "play"). If the two disagree, the player feels cognitive dissonance. The official word is **ludonarrative dissonance**. Game designer Clint Hocking coined it in 2007.

The slide example (called "arguable") is a hero who shoots many people in play but forgives one killer in the story. Say "it can be argued that".

The fix is in **Sleeping Dogs**. You play an undercover cop who pretends to work for the mafia. Fighting well gives **Triad** points ("+15 counter"). Hurting innocent people costs **Cop** points ("−5 innocent hurt"). The rules now push you to act like the story's character.

In the exam: "The story and the gameplay do not fit." Name the term, say who coined it, and give a fix.
Full detail: Part 2 below.

**Idea 4: People do not choose by the average (expected value and risk aversion)**

First, **expected value (EV)**. It means the average result if you repeat a choice many times. Daily example: a coin flip pays 10 coins on heads and 0 on tails. The average is 0.5 × 10 + 0.5 × 0 = 5 coins. So EV = (chance × result) added up for each outcome.

The slide's experiment:
- Choice A: gain 24,000 HKD (Hong Kong dollars) for certain. EV = 24,000.
- Choice B: 80% chance to gain 32,000 HKD, 20% chance of nothing. EV = 0.8 × 32,000 + 0.2 × 0 = 25,600.

B is better on average by 1,600 HKD. Yet about 80% of people take A. The official word is **risk aversion**. It means people prefer a sure result over a risky one, even when the risky one has a higher average. So safe moves are popular in games with random hits, such as XCOM.

In the exam: you may compute an EV, then name the behaviour.
Full detail: Part 3 below (3.1).

**Idea 5: A loss hurts more than an equal gain pleases (loss aversion)**

Daily example: losing 100 dollars feels worse than finding 100 dollars feels good. The official word is **loss aversion**: a loss hurts more than an equal gain pleases.

The same numbers as losses: Choice A: lose 24,000 HKD for certain, EV = −24,000. Choice B: 80% chance to lose 32,000 HKD, 20% chance to lose nothing, EV = 0.8 × (−32,000) + 0.2 × 0 = −25,600. B is worse on average, yet about 70% pick B. The official word is **risk-seeking**: people gamble to avoid a sure loss. So people take the sure thing for gains, and gamble for losses.

Game example (slide): in **XCOM** players usually play safe. The designers added the **Viper**, an enemy that grabs a soldier and kills them in a few turns. Now a soldier is about to be lost, so players take risky moves to save them. Taking something away is very emotional, and worse than never giving it.

In the exam: "Players hate this penalty. Why?"
Full detail: Part 3 below (3.2).

**Idea 6: The same rule can be loved or hated (framing)**

Daily example: "90% of patients live" sounds better than "10% of patients die". The official word is **framing**. It means how you word something, as a gain or as a loss. This changes what people choose.

The slide's disease experiment has 1200 people. "Save 400" (gain frame) equals "800 will die" (loss frame): 1200 − 400 = 800. The gambles match too (1200 / 3 = 400 saved on average). About 70% take the sure "save 400", but about 80% gamble in the loss frame.

Game example (slide): **World of Warcraft rested XP** (XP = experience points, which raise a character's level). Blizzard wanted players to log off and rest. Version 1: if you use up your rested XP, you get a 50% penalty. "People hate it." Version 2: less XP by default, but a 100% bonus if you rest. "People love it." The numbers are the same:
- Version 1: rested = 100 XP per kill, tired = 100 × (1 − 0.50) = 50.
- Version 2: default = 50, rested = 50 × (1 + 1.00) = 100.

Only the wording changed. The designers "flipped the design".

In the exam: keep the numbers and flip the frame. Make the lower state the default and call the higher state a bonus.
Full detail: Part 3 below (3.3).

**Idea 7: Immersion belongs to the machine, presence belongs to you**

**Immersion** is the technical quality of a system and its ability to engage your senses. It refers to the system. Daily example: a cinema with a huge screen and loud speakers. **Presence** is the feeling of really "being there" in the virtual place. It refers to the user. Daily example: you forget the cinema and flinch when the monster jumps.

A very immersive headset does not guarantee presence, because the user's own characteristics matter too.

In the exam: a multiple-choice trap. "Immersion refers to the user" is false.
Full detail: Part 4 below (4.1).

**Idea 8: Flow needs challenge that matches skill**

Daily example: a sport with a friend of your own level. The official word is **flow**: being "in the zone", with complete focus and effortless engagement (Csikszentmihalyi). It has two conditions: **optimal challenge** (you feel able to meet the demands) and **high motivation**. It has six effects: intense concentration, action and awareness merge, loss of self-consciousness, sense of control, time feels different, and the activity is its own reward (an **autotelic experience**).

Now the **flow channel**. On a graph, skill is the horizontal line and challenge is the vertical line. A diagonal band is the channel. Above it is **anxiety**. Below it is **boredom**.
- **A1**: the player starts, skill and challenge match, in the channel.
- **A2**: skill went up, challenge stayed. Boredom, right of the channel. Fix: raise the challenge (up to A4).
- **A3**: challenge went up, skill stayed. Anxiety, above the channel. Fix: raise skill by practice (right to A4).
- **A4**: back in flow at a higher level.

Five design rules: start low; increase gradually; fast enough to prevent boredom; not so fast as to cause frustration; let the player reach the goal.

In the exam: "The game is too hard / too boring." Say which point the player is at and which way to move them.
Full detail: Part 4 below (4.2 and 4.3).

**Idea 9: The best difficulty line is wavy, not straight**

Daily example: a workout has hard intervals and rest. The slide says "tense and release" gives the greatest pleasure. So the ideal difficulty line rises in waves and stays inside the flow channel. A steep step (**A**) is a rapid increase: boss monsters, climactic battles. A flat step (**B**) is a slower increase: bonus levels, treasure areas, easy minion enemies (weak, common foes).

Game example (slide): **Monster Hunter**. Hunt, gather materials, craft weapons, hunt harder monsters. The hunt is tension. Gathering and crafting are release.

In the exam: "Is this new element good?" Ask whether it adds tension (A) or release (B).
Full detail: Part 4 below (4.4 and 4.5).

**Idea 10: Rewards make behaviour happen more (reinforcement)**

Daily example: a dog gets a bone each time it sits, so it sits more. The official word is **reinforcement**. It means giving a person something they like, so the behaviour happens more. Rewards give more of a behaviour. Punishment gives less. The result is predictable, manipulable behaviour, with an addiction risk (the slide writes "addiction?").

Game example: the slide offers "a free game" or "more weapons" for playing again. In Sleeping Dogs, +15 for a counter is a reward and −5 for hurting an innocent is a punishment.

In the exam: "To get more of X, reward it. To get less of Y, punish it." Add one line on ethics if the question mentions social impact.
Full detail: Part 5 below.

**Idea 11: Your mind has a small "desk" (information processing, attention, cognitive load)**

Daily example: you forget a phone number unless you repeat it. The slide's model has three stores:

```
Stimuli -> Sensory memory -> (attention) -> Working memory <-> Long-term memory
           3-7 units          the gate       7-9 units          infinite?
           0.5-3 seconds                     5-15 s without     permanent?
                                             rehearsal
```

**Sensory memory** holds what you saw and heard for a moment. **Attention** is the gate: only what you attend to passes. **Working memory** is the small desk where you think, and it is the bottleneck. **Rehearsal** means repeating or practising. It keeps an item alive and moves it into **long-term memory**. Too much to track gives **cognitive overload**. Designers make an **attention map**: a list of everything that asks for attention at one time. The slide's strategy-game screenshot has eight such things, at the limit of 7–9.

Game examples: Mario's jump is rehearsed thousands of times. In Zelda, the Magnesis rune comes with a small room that needs it. **Nested tooltips** keep the screen light: hover on a word to open a box, then on a word inside it to open another. The five cognitive domains are Planning, Calculation, Concentration, Speed and Remembering.

In the exam: "The player is overwhelmed." Say working memory holds only 7–9 units, then show less, show it when needed, and teach one skill at a time.
Full detail: Part 6 below.

**Idea 12: A choice matters when the player believes it matters (meaningful choice and convexity)**

A **meaningful choice** is one the player perceives as having a significant consequence for the game goal. The key word is *perceived*. It works even if the real change is small.

Should a story branch forever? No. With 3 options at each of 10 steps, you need 3¹⁰ = 59,049 endings. Nobody can write that, and cutting branches with "die" makes the choices traps.

The answer is **convexity**: a diamond shape. One choice, then many, then one again. All routes reach the same sub-goal (a smaller goal on the way to the main one). Some routes are "better", none is win-or-die. The narrow point **A** is a fixed-order moment: intense learning, such as a boss. The wide part **B** is "any order": trial and error, exploring.

Game example (slide): **FTL: Faster Than Light**. Inside one sector you pick among many beacons (stops on the star map), but you leave by one exit. The map of sectors is also a diamond.

In the exam: "Should the story branch a lot?" Say no, name convexity, and say why.
Full detail: Part 7 below (7.2, 7.3, 7.4).

**Idea 13: Eight natures of choice, three weak and five strong**

Remember **HOU are weak, DWILO are strong**. Weak: **Hollow** (lacking consequence), **Obvious** (leaves no choice to be made), **Uninformed** (an arbitrary decision, such as "left door or right door?" with no clue). Strong: **Dramatic** (strongly connects to feelings), **Weighted** (good and bad in every choice, such as heavy armour: more defence, slower rolling), **Immediate** (effects are immediate), **Long-term** (effects over an extended period), **Orthogonal** (distinct from each other, not only "shades of grey", such as a stealth, mage or tank build).

In the exam: label a choice and, if it is weak, fix it.
Full detail: Part 7 below (7.5).

**Idea 14: People hate losing all the time (play equity)**

Daily example: a big player always beats a small player at table tennis, and the small player stops asking. Slide research on rats (Jaak Panksepp): the big rat must let the small rat win at least **30%** of the time, or the small rat stops inviting it to play. The slide's conclusion: "People hate losing all the time, even if it is expected." The official word is **play equity**: everyone should win often enough to keep playing.

Two tools:
- **Matchmaking**: a matching algorithm pairs players of similar skill, using statistics such as K/D (kills divided by deaths). Example: Apex Legends.
- **Catch-up item**: a random item that sometimes beats the best player. Example: the blue shell in Mario Kart.

Both keep challenge close to skill (flow theory).

In the exam: "New players lose all the time." Name play equity and give both tools.
Full detail: Part 8 below.

**Idea 15: MDA, the frame for judging any design**

Daily example: a chef writes a recipe (rules), the cook follows it (what happens), the guest enjoys the taste (feeling). The chef can only change the recipe. **MDA** has three layers:
- **Mechanics**: the rules, data and algorithms the designer builds. Zelda: Breath of the Wild example: weapons break.
- **Dynamics**: the run-time behaviour (what happens while the game runs) when mechanics meet the player's input and each other. Example: a weapon breaks mid-fight, so the player swaps weapons.
- **Aesthetics**: the emotional responses of the player, such as shock and challenge. It means feelings, not graphics.

The designer works M → D → A. The player meets the game A → D → M: first the feeling, later the rules. So you **back-propagate**: decide the target feeling first, predict which dynamics create it, then design mechanics for those dynamics.

In the exam: this is the biggest topic. It was a 5-mark question in 2025-26.
Full detail: Part 10 below (10.1 and 10.2).

**Idea 16: The eight kinds of fun, and how to judge a feature with MDA**

Do not write "it is fun". Name one of the eight: **Sensation** (sense-pleasure), **Fantasy** (make-believe), **Narrative** (drama), **Challenge** (obstacle course), **Fellowship** (social framework), **Discovery** (uncharted territory), **Expression** (self-discovery), **Submission** (pastime). Hook: "Some Fans Never Complain; Friends Discover Every Secret."

A feature is not good or bad by itself. It is good if its dynamics support the target aesthetic. Example: **Flower** aims for calm, so levels, spells and time limits would fight that. Zelda's open world was tested the same way: a few towers lured players along a "guide rope", so that design was rejected.

In the exam: "Is feature X good or bad? Use MDA."
Full detail: Part 10 below (10.3, 10.4, 10.5).

**Smaller topics you should recognise**

- **Interactive storytelling**: "Do, don't show". Three delivery ways: cinematics, in-game dialogue, in-game items. Disco Elysium has over 1,000,000 words. (Part 7, 7.1)
- **History**: Tennis for Two (1958); Atari VCS (1977); the 1983 crash (revenue down 97% by 1985); Nintendo's "entertainment system" revival (the NES console); Yamauchi chose Philips in 1991; cartridges read faster, discs hold more (650 MB against 64 MB); Iwata's Blue Ocean Strategy (find new customers instead of fighting rivals; Wii, DS). (Part 9)
- **Extra toolbox** *(extra, not on slides)*: core loop (the short cycle you repeat), dynamic difficulty adjustment (the game changes difficulty as you play), feedback loops, motivation types. (Part 11)
- **Social impact** (reinforcement and addiction; serious games that teach) and **screenshot technique questions**: see Q5 and Q4 in "How this gets examined".

### 4. How to answer the exam questions, step by step

**Question type 1: "Explain the MDA framework in your own words" (5 marks)**

Sentence frame: "MDA stands for ___. A game is used differently by each player, so results are unpredictable. Mechanics are ___ (example). Dynamics are ___ (example). Aesthetics are ___ (example). The designer goes M → D → A. The player goes A → D → M. So we decide the target feeling first."

Model answer: MDA stands for Mechanics, Dynamics and Aesthetics. It helps us analyse and design games. Each player uses a game differently, so the result is hard to predict. Mechanics are the rules and numbers. In Zelda: Breath of the Wild, weapons break after some hits. Dynamics are what happens in play. A sword breaks in a fight, so the player switches weapon. Aesthetics are the feelings, such as shock and challenge. The designer can only change the mechanics, but the player first feels the aesthetics. So we decide the target feeling first, then plan the dynamics and mechanics that create it. Draw the diagram with M → D → A and A → D → M.

**Question type 2: "Is feature X good or bad? Use MDA" (5 marks, for example the horror puzzle)**

Recipe: (1) state the target aesthetic in one phrase; (2) state your assumptions; (3) list two or three mechanics; (4) describe the dynamics, with a theory as the reason; (5) name the resulting emotion and compare it with step 1; (6) give a verdict and one change that would flip it.

Short model answer (puzzle is bad): A horror chase game wants fear and tension, then relief. I assume the monster reaches the player in a few seconds and the puzzle needs careful thought. The mechanics are search, combine objects, and a monster that always chases. A puzzle uses working memory, which holds only 7–9 units for 5–15 seconds without rehearsal. The chase interrupts every few seconds, so the half-solved puzzle is forgotten (cognitive overload). Players die and repeat the search, and by loss aversion losing progress hurts. Challenge is far above skill, which is the anxiety zone. The emotion is frustration, not fear. So the puzzle is bad under these assumptions. It would be good if puzzles were short and progress were kept. The other side: short puzzles that pin the player in a dangerous place build tension.

**Question type 3: "Explain a theory and apply it to this game or picture" (about 10 marks)**

Sentence frame:
1. "The theory is ___. In my own words, it means ___."
2. "A daily example: ___."
3. "In this game, the picture shows ___."
4. "So the theory predicts ___ for the player."
5. "My fix is ___. The rules or numbers stay, but ___ changes."

Model answer (loss aversion and framing, on a mobile game with a "fatigue" rule): Loss aversion means a loss hurts more than an equal gain pleases. After two hours the XP drops by 50%. Players treat the normal rate as theirs, so the rule feels like a loss. My fix is to flip the frame, as World of Warcraft did. Old frame: normal 100 XP, fatigued 100 × (1 − 0.5) = 50 XP. New frame: base 50 XP, rested 50 × (1 + 1.0) = 100 XP. The numbers are the same, but the player now sees a bonus for resting, which is also reinforcement.

Quick frames for other theories:
- Flow: say which point (A1 to A4) the player is at, then move them back into the channel.
- Ludonarrative dissonance: "The story says ___ but the gameplay rewards ___. This is ludonarrative dissonance (Hocking, 2007). Fix: change the mechanics, the story, or add a reason in the story."
- Meaningful choice: "Does the player perceive a consequence? Which nature is it? Does the structure return to one point (convexity)?"
- Play equity: "Weak players lose nearly always, so they quit. Fix with matchmaking or a catch-up item."

**Question type 4: "Name four techniques in this screenshot" (2 to 4 marks)**

Scan the picture in layers (sky, terrain, characters, overlay). Pick four named techniques from different groups. Write each as: technique — object — visual clue — how it works. Never write "C#", "3D models" or "textures". Use the checklist table in the note. Example: "Screen-space reflection — the wet road — neon signs are mirrored on it — the shader looks up the depth buffer (a picture of how far each pixel is) to find the reflected pixel."

**Question type 5: calculations (expected value)**

Steps: (1) list each outcome and its chance; (2) multiply each chance by its result; (3) add the answers; (4) compare and name the behaviour.

Worked example (from the note): "300 gold for certain" or "70% chance of 500 gold, 30% chance of nothing". EV of the gamble = 0.7 × 500 + 0.3 × 0 = 350, more than 300. Most players still take the sure 300: risk aversion. With losses ("lose 300 for certain" or "70% chance to lose 500"), the gamble's EV is −350, worse than −300. Yet most people gamble: risk-seeking to avoid a loss.

### 5. Quick check

1. Which GEQ module is used at intervals during play?
Answer: The In-game module (14 items).

2. What is the difference between immersion and presence?
Answer: Immersion belongs to the system. Presence is the user's feeling of being there.

3. A coin pays 10 on heads and 0 on tails. What is the expected value?
Answer: 0.5 × 10 + 0.5 × 0 = 5.

4. Are people risk-averse or risk-seeking for a sure gain? For a sure loss?
Answer: Risk-averse for a gain. Risk-seeking for a loss.

5. Why did players love WoW rested XP version 2 and hate version 1?
Answer: The numbers were the same. Version 1 framed a loss. Version 2 framed a gain.

6. Skill rose but challenge did not. Which point, which feeling, what fix?
Answer: A2, boredom. Raise the challenge to reach A4.

7. Put in order: Mechanics, Aesthetics, Dynamics. Which order does the designer use, and which the player?
Answer: Designer: Mechanics, Dynamics, Aesthetics. Player: Aesthetics, Dynamics, Mechanics.

### 6. Where to go next

1. Read the ★ Parts of this note first: Part 3 (loss aversion and framing), Part 4 (flow channel), Part 7 (convexity), Part 10 (MDA). Then read Parts 1, 2, 5, 6 and 8.
2. Read "Common mistakes" and "Check yourself" at the end of this note.
3. Practise the section "Lecture 12 — Game Design Theory" in `6 - MC Question Bank.md`.
4. Practise the design-analysis questions in `3 - Mock Exam A.md` and `4 - Mock Exam B.md`.
5. Read the worked past-paper design questions in `2 - Past Papers Worked Solutions.md`, and compare them with Q1 to Q3 in "How this gets examined".
6. Learn the Part 9 history table last. It is mostly facts for multiple-choice questions.

---

## The lecture in one minute

- A game can be evaluated scientifically with a survey: the **Game Experience Questionnaire (GEQ)**, which has a core, a social presence, a post-game and an in-game module.
- **Cognitive dissonance** is the discomfort of holding contradicting beliefs and actions. In games the special case is **ludonarrative dissonance**: gameplay and story contradict each other.
- People are **risk-averse** for gains and **risk-seeking** for losses. **Loss aversion**: a loss hurts more than an equal gain pleases. So the same system can be loved or hated depending on its **framing** (World of Warcraft rested XP).
- **Immersion** belongs to the system; **presence** belongs to the user. **Flow** is the "zone" state. It needs challenge that matches skill. Too hard gives anxiety, too easy gives boredom. The path between is the **flow channel**, and the ideal difficulty curve inside it is **wavy**: tense and release, with rapid increases (bosses) and slower increases (bonus levels).
- **Reinforcement**: rewards give more of a behaviour, punishment gives less. Behaviour becomes predictable and manipulable (addiction risk).
- The **information processing model**: stimuli → sensory memory → (attention) → working memory ⇄ long-term memory. Working memory is small and short, so control how much you show and let the player rehearse.
- **Meaningful choices** are *perceived* to have significant consequences. Do not branch forever; use **convexity**: one → many → one.
- **Play equity**: people hate losing all the time. Use matchmaking (FPS) or a random catch-up item (Mario Kart's blue shell).
- **History**: Tennis for Two (1958) → arcades → Atari → the 1983 crash → Nintendo's revival → Nintendo vs Sony → Blue Ocean (Wii, DS).
- **MDA** (Lecture 4): Mechanics → Dynamics → Aesthetics. The designer builds from mechanics; the player feels aesthetics first. Decide the aesthetic first and back-propagate.

| Question the exam asks | Tool from this lecture |
|---|---|
| "Explain the MDA framework and how it helps" | Part 10: three layers, two views, back-propagation, diagram |
| "Is feature X good or bad in game Y? Use MDA" | Part 10 for the frame, then flow (Part 4), cognitive load (Part 6), loss aversion (Part 3) as the reasons |
| "Players hate this penalty. Why? Fix it." | Loss aversion and framing (Part 3), flipping the design |
| "The game is too hard / too boring. Analyse." | Flow channel and wavy difficulty curve (Part 4), play equity (Part 8) |
| "The story and the gameplay do not fit." | Ludonarrative dissonance (Part 2) |
| "The player is overwhelmed by the screen." | Information processing model, attention map, nested tooltips (Part 6) |
| "Should the story branch a lot?" | Meaningful choice, convexity, the 8 natures of choice (Part 7) |
| "How do we measure if the game is good?" | GEQ (Part 1) |
| "Name four techniques in this screenshot" | Method and checklist in "How this gets examined" |
| MCQ on dates, names, numbers | Part 9 history table, the numbers box in each Part |

---

## Words you need

| Term | Slide wording | In plain words |
|---|---|---|
| GEQ | "game experience questionnaire (GEQ)", one of the tools (surveys) to evaluate how good a game is | A standard survey. Players rate statements such as "I felt bored" from 0 to 4. |
| Cognitive dissonance | "an uncomfortable mental state that occurred when there is contradictory values, attitudes, or perspectives" | The bad feeling when what you do and what you believe do not match. |
| Ludonarrative dissonance | Gameplay (ludic) and story (narrative) in conflict; "Coined by game designer Clint Hocking in 2007" | The game makes you do one thing while the story says another. |
| Risk aversion | "human's preference for a certain outcome over a risky one, even if the risky option has a higher potential return" | People take the sure thing. |
| Risk-seeking | Rejecting "a certain thing in favor of a gamble of lower or equal expected value" | People gamble even when the gamble is worse on average. |
| Expected value | "Expected value for Choice B is 25600HKD" | Average result: sum of probability × outcome. |
| Loss aversion | "a cognitive bias where the psychological pain of a loss is felt more intensely than the pleasure of an equivalent gain" | Losing $100 hurts more than winning $100 feels good. |
| Framing | "Do we view something as a gain or as a loss?" | The same facts, worded as a gain or as a loss, lead to different choices. |
| Immersion | "the technical quality of a virtual environment and a system's ability to engage a user's senses. It refers to the system" | How well the hardware and software surround your senses. |
| Presence | "the psychological feeling of actually 'being there' in that virtual space. It refers to the user" | The feeling in your head that you are in the game world. |
| Flow | "a psychological state of complete immersion and focus where the player is effortlessly engaged in the activity" | Being "in the zone". |
| Flow channel | The band between Anxiety and Boredom on the challenge–skill graph | The safe corridor where challenge matches skill. |
| Autotelic experience | "Experience of the activity as intrinsically rewarding" | Doing it is its own reward. |
| Reinforcement | "the provision for a person of something that he or she likes"; a "stimulus which strengthens or increases the probability of a specific response" | Reward a behaviour and it happens more. |
| Sensory / working / long-term memory | Capacity 3–7 units, 0.5–3 s / 7–9 units, 5–15 s without rehearsal / "infinite?", "permanent?" | Three stores. The middle one is the bottleneck. |
| Rehearsal | The loop arrow on working memory | Repeating something so it stays in mind and can be stored. |
| Cognitive overload | "Too much information can cause cognitive overload" | More things to track than working memory can hold. |
| Attention map | "develop an attention map that the game requires" | A list of everything on screen that asks for the player's attention at one time. |
| Meaningful choice | "perceived by the player as having significant consequences to the game goal" | A choice the player believes matters. |
| Convexity | "Starts with a single choice, widens to many choices, returns to a single choice" | A diamond shape: 1 → many → 1. |
| Orthogonal choice | "choices distinct from each other", "Not just 'shades of grey'" | Options that differ in kind, not only in amount. |
| Play equity | "fair play?"; "People hate losing all the time, even if it is expected" | Everyone should win often enough to keep playing. |
| Blue Ocean Strategy | "targeting non-gamers and creating uncontested market space" | Do not fight rivals on their ground; find new customers. |
| Mechanics (Lec 4) | "the in-game components, i.e. data representation and algorithm" | The rules and systems the designer writes. |
| Dynamics (Lec 4) | "run-time behavior of mechanics acting on player's input and other mechanics' output" | What actually happens when the rules are played. |
| Aesthetics (Lec 4) | "the desirable emotional responses evoked in the player, given the dynamics" | The feelings the player gets. |

---

## Part 1 — Evaluating a game scientifically: the GEQ (slides 2–7)

> **In plain words.** "Is this game good?" is an opinion. A designer needs a way to measure it, like a hotel feedback form. The GEQ is a standard survey with four modules, and the exam asks which one is used when.
>
> **Words in this part.** *GEQ* = Game Experience Questionnaire, a standard survey about how players felt. *module* = one separate set of survey questions. *item* = one statement the player rates. *Core* = module about how you felt while playing. *Social Presence* = module about feelings toward other players. *Post-game* = module about how you felt after playing. *In-game* = short module answered during play. *schadenfreude* = joy at another person's bad luck. *playtest* = letting real players try the game.

**The problem.** "Is this game good?" is an opinion. A designer needs a repeatable way to measure the player's experience so that two versions of a game can be compared.

**Slide wording (slide 3).** "How can we evaluate how 'good' a game is? One of the tools (surveys) we can use is game experience questionnaire (GEQ)." "The questionnaires are applied after the game. Except, the in-game questionnaire, which can be used in interval during gaming." The picture is the cover of the GEQ report from TU/e (Eindhoven University of Technology) by IJsselsteijn, de Kort and Poels.

**How it works.** The player reads a list of statements and rates each one on a five-point scale (the same scale on all four slides):

```
not at all   slightly   moderately   fairly   extremely
    0           1           2           3          4
```

★ **The four modules** (know the names, when each is used, and one or two example items):

| Module (slide) | When it is filled in | Items shown on the slide | Example items quoted from the slide |
|---|---|---|---|
| **Core** (4) | After play; "how you felt while playing" | 1–32 shown (slide 7 refers to a core item 33, so the full list has 33) | "I felt skilful", "I thought it was fun", "I felt bored", "I felt challenged", "I lost track of time", "I felt frustrated", "I was deeply concentrated in the game" |
| **Social Presence** (5) | After play with other people | 17 | "I empathized with the other(s)", "I felt connected to the other(s)", "I felt jealous about the other(s)", "I felt revengeful", "I felt schadenfreude (malicious delight)" |
| **Post-game** (6) | After play; "how you felt after you finished playing" | 17 | "I felt revived", "I found it hard to get back to reality", "I found it a waste of time", "I felt proud", "I had a sense that I had returned from a journey" |
| **In-game** (7) | **During** play, at intervals | 14, each copied from the core module | "I felt bored" (Core 16), "I felt frustrated" (Core 29), "I felt challenged" (Core 26), "I felt completely absorbed" (Core 5) |

Why the in-game module is short: you interrupt the player to ask, so you want few questions. It reuses core items so the two sets of scores can be compared.

(extra, beyond the slides) The GEQ authors group the core items into seven scores: competence, sensory and imaginative immersion, flow, tension/annoyance, challenge, negative affect, positive affect. You can see these in the items: "I lost track of time" measures flow, "I felt bored" measures negative affect.

**Slide example.** No game is named; the slides show the four questionnaires.

**Extra example (beyond the slides).** You have two versions of a horror level, one with a puzzle and one without. Give 20 players each version, then compare the average of "I felt frustrated", "I felt challenged" and "I felt bored". Higher "challenged" with no rise in "frustrated" means the puzzle works.

**Use it in an analysis answer.** When a question asks "how would you check that this change is better?", answer: "Run a playtest and measure with the GEQ: the in-game module at intervals during play, and the core and post-game modules after play. Compare items such as 'I felt frustrated' and 'I felt challenged' between the two versions." This is the "scientific way" of slide 2.

**Memory hook.** **C-S-P-I**: **C**ore, **S**ocial presence, **P**ost-game, **I**n-game. Only the **I**n-game one is used **I**n the middle of play.

---

## Part 2 — Cognitive dissonance and ludonarrative dissonance (slides 8–12)

> **In plain words.** If what you do does not match what you believe, you feel bad. In games, the story and the gameplay can disagree in the same way. Sleeping Dogs shows how to fix this, and the exam uses it in design-analysis answers.
>
> **Words in this part.** *cognitive dissonance* = bad feeling when your beliefs and actions do not match. *rationalise* = find an excuse so the action feels acceptable. *ludic* = about play and gameplay, from a Latin word. *narrative* = the story told by cutscenes and dialogue. *ludonarrative dissonance* = gameplay and story contradict each other. *mechanics* = the rules and systems of a game. *NPC* = non-player character, a character the computer controls. *cutscene* = a short film inside a game.

Slide 8 opens the main section: "Game Design Theories — To support making game design decision". Each theory below is a tool for justifying a design decision.

### 2.1 Cognitive dissonance (slides 9–10)

**Slide wording (slide 9).**
- "Cognitive dissonance is an uncomfortable mental state that occurred when there is contradictory values, attitudes, or perspectives."
- "This psychological tension can lead to stress, guilt, or anxiety."
- "Because of the tension, Cognitive Dissonance Theory assumes that the person will act so as to reduce the conflict to reduce this discomfort."
- "They can do so by changing their beliefs, changing their behaviors, or rationalizing the conflict."

**In plain words.** If what I do does not match what I believe, I feel bad. I will then do one of three things to stop the bad feeling.

**The slide's diagram (slides 9 and 10), redrawn:**

```
   BELIEF: "smoking is unhealthy"
            |
            v
   +---------------------+          +--> CHANGE ACTION (behaviour)
   | COGNITIVE DISSONANCE|          |      "I don't smoke anymore"
   | unpleasant tension: |--solution+
   | belief and action   |          +--> CHANGE BELIEF
   | are inconsistent    |          |      "the research on smoking is not conclusive"
   +---------------------+          |
            ^                       +--> RATIONALISE (change how you see the action)
            |                              e.g. "it is only a few a day" (my wording;
   ACTION: "I smoke"                        the slide gives no sentence for this one)
```

★ **The three ways to reduce dissonance (slide 10):** "(1) change behavior, (2) belief, or (3) rationalizing". Slide 9's picture labels the third one "Change Action Perception".

**Extra example (beyond the slides).** A player believes "I am a good person" but the game rewards stealing from villagers. The player either stops stealing (change action), decides "they are only NPCs" (change belief), or says "I need the gold to save the world" (rationalise).

### 2.2 Ludonarrative dissonance ★ (slide 11)

**The problem.** A game tells a story two ways at once: through cutscenes and dialogue (narrative), and through what the player does with the controller (ludic, from Latin *ludus*, play). If the two disagree, the player feels the cognitive dissonance of Part 2.1.

**Slide wording.** "Coined by game designer Clint Hocking in 2007." "An (arguable) example: (gameplay/ludic) a game with (an apocalyptic setting) where the main character shoot down a lot of people; (story/narrative) see the killer that hurt the main character's father, trying to kill the killer, but forgives the killer."

**The slide's picture.** Two screenshots joined by a double arrow:

```
   [ Gameplay ]  <======= Conflict =======>  [ Story ]
   sneaking up on and killing                 the hero spares the one
   many nameless enemies                      person she hunted all game
```

The slide does not name the game. The screenshots look like The Last of Us Part II. The slide calls the example "arguable", so in an answer say "it can be argued that".

**Extra example (beyond the slides).** In the Uncharted series the cutscenes show Nathan Drake as a likeable, joking treasure hunter, while in gameplay he shoots hundreds of people. (Extra: Hocking's original article was about BioShock.)

### 2.3 Sleeping Dogs: making mechanics agree with the story (slide 12)

**Slide wording.** Title "Sleeping Dog". "You play as an undercover cop (pretending to be working for the mafia)." "You get punished for 'accidentally' hitting civilian."

**What the pictures show.** The left screenshot is the mission-complete screen with two separate tracks: **Cop Score** (shield icons) with a "Cop Experience" bar, and **Triad Score** (triangle icons) with a "Triad Experience" bar. The right screenshot is a street fight with two pop-ups: "−5 INNOCENT HURT" on the cop track and "+15 COUNTER" on the triad track.

**Which theory point it illustrates.** This is the *fix* for ludonarrative dissonance. The story says "you are a policeman pretending to be a gangster". So the mechanics score both sides: fighting well earns triad points, hurting innocents costs cop points. The rules now push the player to behave as the story's character would.

**Use it in an analysis answer.** Write four steps:
1. What does the story say the character is or wants?
2. What do the mechanics reward the player for doing?
3. If 1 and 2 conflict, name it: "this is ludonarrative dissonance (Hocking, 2007); the player feels uncomfortable and the story is less believable".
4. Give a fix. (My own bridge, not on the slide: the three ways to reduce cognitive dissonance become three design fixes. *Change the action*: change the mechanics so they reward story-consistent play, as Sleeping Dogs does. *Change the belief*: rewrite the story so the character fits the gameplay. *Rationalise*: add a reason inside the fiction, for example "the enemies are robots".)

---

## Part 3 — Risk aversion, loss aversion and framing (slides 13–23)

> **In plain words.** People do not choose by the average result. They play safe to keep a gain and gamble to avoid a loss. The same rule can feel good or bad depending on its wording, so the exam asks you to explain and flip a frame.
>
> **Words in this part.** *risk aversion* = preferring a sure result over a risky one. *risk-seeking* = choosing a gamble even when it is worse on average. *expected value (EV)* = the average result if you repeat a choice many times. *loss aversion* = a loss hurts more than an equal gain pleases. *framing* = wording the same facts as a gain or a loss. *Σ* (say 'sigma') = add up all the terms. *XP* = experience points that raise a character's level. *MMORPG* = a huge online role-playing game with many players. *turn-based* = players act one after another, not at the same time. *HKD* = Hong Kong dollars.

### 3.1 Risk aversion (slide 13)

> **How to read this.** EV means expected value, the average result if you repeat a choice many times. First, list each outcome with its chance. Second, multiply each chance by its result. Third, add the answers. For Choice B, 0.8 × 32,000 = 25,600 and 0.2 × 0 = 0, so EV = 25,600. Choice A is certain, so its EV is 24,000. B is higher by 1,600, but about 80% of people pick A. That gap between the average and the real choice is risk aversion.

**The problem.** Designers put probabilities everywhere (hit chance, loot drops). To predict what players will do, you need to know how people really choose under risk. They do not simply pick the highest average.

**Slide wording.** "It refers to human's preference for a certain outcome over a risky one, even if the risky option has a higher potential return." "People who choose to reject a certain thing in favor of a gamble of lower or equal expected value is known as **risk-seeking behavior**." "This is used to model investors in finance."

**The slide's experiment, with the working.** Expected value (EV) = Σ probability × outcome.

```
Choice A: gain 24,000 HKD for certain            EV = 24,000        <-- ~80% of people pick this
Choice B: 80% gain 32,000 HKD, 20% get nothing   EV = 0.8 × 32,000 + 0.2 × 0
                                                    = 25,600
```

B is better on average by 1,600 HKD, yet about 80% of people take A. That is risk aversion.

### 3.2 Loss aversion ★ (slides 14–15)

**The slide's second experiment (slide 14).** Now the same numbers are losses.

```
Choice A: lose 24,000 HKD for certain            EV = −24,000
Choice B: 80% lose 32,000 HKD, 20% lose nothing  EV = 0.8 × (−32,000) + 0.2 × 0
                                                    = −25,600      <-- ~70% of people pick this
```

(The slide writes "20% chance, get nothing"; here it means you lose nothing.) B is worse on average, yet about 70% gamble. People flip from risk-averse to risk-seeking when the sure thing is a loss.

**Slide wording (slide 15).** "Loss aversion is a cognitive bias where the psychological pain of a loss is felt more intensely than the pleasure of an equivalent gain." "Human will prioritize a sure win, but will gamble to avoid a loss."

★ **"From a game design perspective, it means:"**
- "Taking something away is very emotional"
- "Giving something then taking away is also emotional"
- "Worse than never giving something the first place"

**Slide example: XCOM (slides 16–17).**
- Setting (16): "XCOM is a turn-based game that is highly based on probability." "You are a commander that decides the movement and actions of a solider." "The solider may or may not hit something based on probability." "Because of risk aversion, people tend to take the safest path and safest action." The screenshots show the tactical map and a shot with "HIT 65%".
- The trick (17): "It introduced a character 'viper' that will grab a solider and instantly kills it in a few turns. Players will attempt to save the soilder as soon as possible. Taking riskier paths and actions to kill the viper ASAP." "Clearly, by placing the player in a 'loss situation', we can evoke strong emotional response."
- Theory point: normal XCOM play shows **risk aversion** (safe moves). The viper puts the player in a **loss frame** (a soldier is about to be taken away), so the player becomes **risk-seeking**. The designer used loss aversion to break passive play and create drama.

**Extra example (beyond the slides).** In Dark Souls, when you die you drop all your souls (currency) at that spot. If you die again before you reach them, they are gone. The walk back is tense because you are trying to avoid a loss, and players take risks to get there.

**Use it in an analysis answer.** "The mechanic takes X away from the player. By loss aversion (the pain of a loss is stronger than the pleasure of an equal gain) this produces a strong emotion. That is good if the aim is tension (XCOM's viper) and bad if the aim is relaxation or if the loss feels unfair."

### 3.3 Framing ★ (slides 18–23)

> **How to read this.** The same facts are worded two ways. Step one: A says "save 400", so the people who die are 1200 − 400 = 800, which is Choice C. Step two: B and D are the same gamble, with a one-third chance that all are saved (1200 / 3 = 400 on average). Step three: see that people pick A in the gain wording and D in the loss wording. For WoW, 100 × (1 − 0.50) = 50 and 50 × (1 + 1.00) = 100, so the two versions are equal.

**The slide's experiment (slides 18–19).** "There is a deadly disease. If you do nothing, 1200 people will die."

```
Frame 1 (gain: "save")                         Frame 2 (loss: "die")
A: you can save 400 people   <-- ~70%          C: 800 people will die because of your choice
B: 33.33% save all 1200;                       D: 33.33% no one dies;        <-- ~80%
   66.66% no one is saved                         66.66% all 1200 die because of your choice
```

Check that they are the same: A saves 400 of 1200, so 1200 − 400 = 800 die, which is C. B and D are the same gamble. Expected number saved in B is 1200 / 3 = 400, the same as A.

**Slide wording (slide 20).** "Choice A and Choice C are the same, while Choice B and Choice D are the same. But people choose differently, why? Because of the framing of the situation. Do we view something as a gain or as a loss? People will take a sure gain, but gamble to avoid a loss. For Choice A and B, we frame it as a gain. But for Choice C and D, we frame it as a loss." Design meaning: "We need to frame the situation to the player."

(extra, beyond the slides) This is the classic "Asian disease problem" of Tversky and Kahneman.

**Slide example: World of Warcraft rested XP (slides 21–23).**
- The aim (21): WoW is an MMORPG; you gain XP from monsters and quests; "Players will farm XP by playing the game in a prolonged setting. Blizzard don't want people to play for too long a period." "They want the characters to rest (a.k.a. log off from the game)."
- Version 1 (22): "You have rested XP. If you get all the rested XP, you will become 'unrested' and have a 50% penalty." "People hate it."
- Version 2 (23): "You will now gain less XP by default. But if you rest the character by logging off, you will become 'rested' and get a 100% bonus XP." "People love it." "The systems are exactly the same. They flipped the design."

Why they are the same, with numbers:

```
Version 1 (penalty frame): rested = 100 XP per kill,  unrested = 100 × (1 − 0.50) =  50
Version 2 (bonus frame):   default =  50 XP per kill, rested   =  50 × (1 + 1.00) = 100
```

In both versions a rested player earns twice what a tired player earns. Version 1 calls the lower rate a loss; version 2 calls the higher rate a gain.

**Link to Lecture 4.** "Flipping the design" is one of the seven problem-solving methods there (Shovel Knight's checkpoints: instead of paying to use a checkpoint, you are rewarded for skipping it).

**Extra example (beyond the slides).** A mobile game can say "you lose your 7-day streak if you miss a day" (loss frame, pressure and guilt) or "log in tomorrow for a bonus chest" (gain frame). The rule is the same.

**Use it in an analysis answer.** "The rule is fine but it is framed as a loss, so loss aversion makes players hate it. Keep the numbers and flip the frame: make the lower state the default and present the higher state as a bonus (as WoW did)."

**Numbers to remember for MCQ:** 24,000 vs 80% of 32,000 (EV 25,600); about 80% take the sure gain; about 70% gamble on the loss; 1200 people, save 400, 33.33%; about 70% choose A, about 80% choose D; WoW 50% penalty vs 100% bonus.

---

## Part 4 — Immersion, presence and flow (slides 24–31)

> **In plain words.** Immersion is what the machine offers. Presence is what the player feels. Flow is the "in the zone" state, and it happens when challenge matches skill, so the best difficulty line rises in waves. The flow graph is a favourite exam question.
>
> **Words in this part.** *immersion* = how well the system surrounds the player's senses. *presence* = the player's feeling of being in the virtual place. *flow* = being fully focused and absorbed in an activity. *flow channel* = the band where challenge matches skill. *anxiety* = the too-hard zone, above the channel. *boredom* = the too-easy zone, below the channel. *autotelic experience* = an activity that is its own reward. *agency* = the feeling that you control what happens. *difficulty curve* = a line showing how hard the game gets over time. *boss* = a strong enemy at the end of a section. *core loop* = a short cycle of actions repeated all game.

### 4.1 Immersion vs presence (slide 24)

**Slide wording.** "**Immersion** is the technical quality of a virtual environment and a system's ability to engage a user's senses. It refers to the system." "**Presence** is the psychological feeling of actually 'being there' in that virtual space. It refers to the user." "But these are academic terms."

**The slide's picture.** A head in profile with a cloud labelled Presence inside it. Two arrows point into the cloud: "(System-) Immersion" from outside, and "User Characteristics" from below. Above the head, presence is split into three parts: **Spatial Presence**, **Involvement**, **Realness**.

```
        [ Spatial Presence | Involvement | Realness ]     <- the three parts of presence
                         \     |     /
   (System-) Immersion --> ( PRESENCE )   <-- in the user's head
                               ^
                      User Characteristics
```

**In plain words.** Immersion is what the machine offers (wide field of view, 3D sound, head tracking). Presence is what the person feels. A highly immersive headset does not guarantee presence, because the user's own characteristics also matter. In everyday speech people say "immersive" for both; the slide warns these are the academic meanings.

**Extra example (beyond the slides).** A VR headset with a wide field of view and spatial audio is high immersion. A player who forgets the living room and ducks when something flies at them has presence. A reader lost in a text adventure can have presence with very low immersion.

**Use it in an answer.** MCQ trap: "immersion refers to the user" is false. Immersion = system, presence = user.

### 4.2 Flow ★ (slides 25–26)

**The problem.** Why do some activities absorb us for hours? If a designer knows the conditions, the game can be tuned to create that state.

**Slide wording (slide 25).** "Flow is a psychological state of complete immersion and focus where the player is effortlessly engaged in the activity." "You are in the flow when you 'zone in'." "Usually when a person's body or mind is stretched to its limits to accomplish something difficult and worthwhile, once the goal is accomplished, great enjoyment." Source on the slide: Csikszentmihalyi, M. (2000), *Beyond Boredom and Anxiety*.

★ **Conditions and effects (slide 26).** The slide puts the two conditions at the bottom with an arrow pointing up to the six effects.

```
   THE EFFECT OF FLOW (6)
   1. Intense and focused concentration on the present moment
   2. Merging of action and awareness
   3. A loss of reflective self-consciousness
   4. A sense of personal control or agency over the situation or activity
   5. A distortion of temporal experience (subjective time is altered)
   6. The activity is intrinsically rewarding ("autotelic experience")
                          ^
                          |
   THE CONDITION OF FLOW (2)
   a. Optimal challenge: a perceived capability to meet the challenging demands of the situation
   b. High motivation: a high motivational force
```

**Memory hook.** Conditions: **C + M** (Challenge that fits, Motivation). Effects: "**C**an **M**y **S**elf **C**ontrol **T**ime? **A**lways" → Concentration, Merging, Self-consciousness lost, Control, Time distorted, Autotelic.

### 4.3 The flow channel ★★ (slides 27–28)

> **How to read this.** The horizontal line is skill. The vertical line is challenge. The diagonal band is the flow channel. First find where the player is. Left of or above the band means anxiety, which is A3. Right of or below the band means boredom, which is A2. Second, move them back. From A2, raise the challenge (arrow up). From A3, raise skill with practice (arrow right). Both arrows reach A4, back in flow.

**The slide's graph.** Horizontal axis: Skills (low 0 → high ∞). Vertical axis: Challenges (low 0 → high ∞). A diagonal white band is the **flow channel**. Above it is **Anxiety**; below it is **Boredom**. Draw it like this:

```
 Challenges
(High)  ^                   /       /   <- FLOW CHANNEL
        |  ANXIETY        /       /        (the band between
        |               /       /           the two lines)
        |         A3 -/-> A4  /
        |          ^/      ^/
        |         /|      /|
        |       /  |    /  |
        |     /   A1 -/-> A2
        |   /       /           BOREDOM
(Low) 0 | /       /
        +--------------------------------------------> Skills
        0 (Low)                             (High)
```

A1 and A4 sit between the two lines. A3 is left of the band (anxiety). A2 is right of the band (boredom).

**Reading the four points (slides 27 and 28).**
- **A1**: "First starts playing"; "skills matching challenges". In the channel, low on both.
- **A2**: skill went up, challenge stayed the same → "skills improved, feeling bored. (give up)". Right of the channel.
- **A3**: challenge went up, skill stayed the same → "feel anxiety concerning his poor performance. (give up)". Above the channel.
- **A4**: "Back in flow, skills matching challenges", now at a higher level. From A2 you reach A4 by **raising the challenge** (arrow up). From A3 you reach A4 by **raising skill** (arrow right), that is, practice.
- "Keeping someone in the flow channel is a delicate balance."

★ **"Implication to game design" (slide 27), five bullets:**
1. "Start with relatively low level of challenge to match starting skill levels"
2. "Gradually increase challenge"
3. "Fast enough to prevent boredom"
4. "Not so fast as to induce frustration"
5. "Lastly, let the player achieve the goal!"

### 4.4 The ideal difficulty curve is wavy ★ (slides 29–30)

**Slide wording (slide 29).** "Flow state is common while developing same Physical, Social, and Mental skills." "Best to introduce skills one at a time, let player master them, move on to new, this results in staggered increase in difficulty (wavy difficulty line)." Caption: "Ideal Game Difficulty Progression"; "A = Rapid Difficulty Increase, B = Slower Increase".

**The slide's picture.** A rising wavy line. Under it is a chain of diamond shapes (the convexities of Part 7). The narrow joints are marked **A** and the wide middles are marked **B**.

```
 difficulty
    ^                                      A
    |                                B    /
    |                          A  .------'
    |                    B    /
    |              A  .------'            steep step = A (rapid difficulty increase)
    |        B    /                       flat step  = B (slower increase)
    |  A  .------'
    |    /
    |---'
    +---------------------------------------------> progress through the game

    A     B     A     B     A     B     A
    *---< o o >-*---< o o >-*---< o o >-*      chain of convexities under the curve:
                                               A = narrow joint (one way through),
                                               B = wide middle (many options)
```

**Slide wording (slide 30).** "Moving straight up, or up and down (fluctuation) within the channel boundary." "Repeating cycles of increasing challenge, with more rewards, more power, and more resources." "This cycle of 'tense and release, again tense and release,' excitement and relaxation oscillation provides the greatest pleasure." The slide shows two flow-channel graphs: one with a straight arrow up the middle of the channel, one with a wavy arrow that swings between the two edges without leaving the channel. The wavy one is the better design.

### 4.5 Typical game mechanisms for the wave (slide 31)

**Slide wording.**
- "High difficulty increase: Boss monsters, climactic battles, quest resolutions" (the A points)
- "Low difficulty increase: Bonus levels, new resource- and treasure-rich areas, series of easy 'minion' enemies" (the B stretches)
- "Overlap introduction of new skills, areas to explore, tools, enemies"

**Slide example: Monster Hunter.** "Hunt monsters → Gather materials → Craft weapons and armors → Hunt more challenging monsters → Gather rarer materials → Craft better weapons and armors → …". Theory point: this loop is slide 30's "repeating cycles of increasing challenge, with more rewards, more power, and more resources". The hunt is the tense part; gathering and crafting are the release. Each cycle raises both challenge (harder monster) and "skill" (better gear plus player practice), so the player climbs the channel. (extra: designers call such a repeated cycle a *core loop*.)

**Extra examples (beyond the slides).**
- Tetris speeds up as the level rises, so challenge grows with the player's skill.
- Left 4 Dead's "AI Director" watches the players' stress and alternates hordes with quiet stretches. That is tense-and-release done by code, and it is a form of *dynamic difficulty adjustment*.

**Use it in an analysis answer.** Say where the player sits on the graph and which way to move them:
- "Players quit because it is too hard" → they are at A3 (anxiety). Lower the challenge, or raise skill with practice and tutorials (move right to A4).
- "Players say it is boring" → they are at A2 (boredom). Raise the challenge (move up to A4): a boss, a new enemy, a new skill.
- "Is this new element good?" → ask whether it adds a B-stretch (release) or an A-spike (tension), and whether the wave stays inside the channel.

---

## Part 5 — Theory of reinforcement (slide 32)

> **In plain words.** If you reward a behaviour, it happens more. If you punish it, it happens less. This makes players predictable, which is useful for design but raises an ethics question about addiction.
>
> **Words in this part.** *reinforcement* = giving something liked so a behaviour happens more. *stimulus* = anything that triggers a reaction. *response* = the action a person takes after a stimulus. *punishment* = something unpleasant that makes a behaviour happen less. *manipulable* = easy to steer or control. *operant-conditioning chamber* = a box where an animal learns by rewards (Skinner box). *loot box* = a paid random reward pack. *gacha* = a game where you pay for a random prize.

**The problem.** How do you make a player do something again, for example play another round?

**Slide wording.** "Reinforcement is the provision for a person of something that he or she likes." A "'stimulus' which strengthens or increases the probability of a specific response."
- "E.g., want a dog to sit on command, give him a bone every time he sits. This 'bone' is reinforcing because he likes it and will result in him sitting when instructed to do so."
- "E.g., want a player to play again, give him 'rewards' such as 'a free game', 'more weapons', 'more enemy spaceships to shoot', 'more fantasy', etc."

★ The right side of the slide:

```
   Rewards     => more behaviour
   Punishment  => less behaviour
          |
          v
   Predictable and manipulable behaviours (addiction?)
```

**The slide's picture.** A box with a rat inside pressing a lever, with signal lights, a speaker, a food dispenser and an electric grid floor. This is the classic operant-conditioning chamber (commonly called a Skinner box; the slide shows it without naming it). The rat learns: press the lever → food, so it presses more.

**In plain words.** People repeat what gets rewarded and stop what gets punished. That makes behaviour predictable, which is useful for design and also dangerous: the "(addiction?)" on the slide is the ethical warning.

**Slide example.** The dog and bone; the arcade-style rewards ("a free game", "more weapons").

**Extra example (beyond the slides).** Loot boxes and gacha pulls reward at unpredictable times. (Extra theory: psychologists call this a variable-ratio reward schedule, and it produces the most persistent behaviour, which is why it is linked to gambling-like play.) Sleeping Dogs in Part 2.3 is reinforcement too: +15 for a counter (reward), −5 for hurting an innocent (punishment).

**Use it in an analysis answer.** "To get more of behaviour X, reward it; to get less of Y, punish it." Then add one line on ethics if the question mentions social impact: reinforcement makes behaviour manipulable, so reward loops built only to keep players paying or playing can lead to addiction.

---

## Part 6 — Information processing, attention and cognitive load (slides 33–39)

> **In plain words.** The mind has a small desk, called working memory, where you think. If the game shows more than the desk can hold, the player is overloaded. Design for this by showing less, showing it at the right time and letting players practise.
>
> **Words in this part.** *information processing model* = a picture of the mind as stores that data moves through. *stimuli* = the sights and sounds that reach you. *sensory memory* = very short store for what you sensed a moment ago. *attention* = the gate that decides what moves on. *working memory* = small short store where you think. *long-term memory* = the store that lasts. *rehearsal* = repeating something so it stays in mind. *encode* = move something into long-term memory. *retrieve* = bring something back out of long-term memory. *cognitive overload* = more to track than working memory can hold. *cognitive load* = how much thinking a task needs. *attention map* = list of what asks for the player's attention at once. *nested tooltip* = a pop-up box that opens another pop-up box. *RTS* = real-time strategy game. *psychomotor* = linking thought with hand movement.

### 6.1 The information processing model ★ (slides 33 and 35)

> **How to read this.** Read the diagram from left to right. First, stimuli enter sensory memory, which keeps 3–7 units for 0.5–3 seconds. Second, only what gets attention passes into working memory, which keeps 7–9 units for 5–15 seconds without rehearsal. Third, rehearsal (the loop arrow) keeps items alive. Fourth, rehearsed items are encoded into long-term memory and can be retrieved later. Everything else is forgotten.

**The problem.** A game throws sights and sounds at the player. How much of it can a person actually take in, hold and learn?

**Slide wording (slide 33).** "Human as an information processing machine." "Often used in the design of serious games, e.g., games for learning." "Closely related to attention and cognitive load." "Not a perfect model (we are human, not machine)."

**The slide's diagram (slide 33, with the "Forget" arrows added on slide 35).** Draw this in the exam:

```
               Forget              Rehearsal Forget
                 ^                  .----.    ^
                 |                  v    |    |
           +-----------+           +-----------+    Encode     +-----------+
 Stimuli   |  Sensory  | Attention |  Working  | ------------> | Long-term |
 --------> |  Memory   | --------> |  Memory   | <------------ |  Memory   |
           +-----------+           +-----------+    Retrieve   +-----------+

 Capacity:  3 – 7 units             7 – 9 units                 infinite?
 Duration:  0.5 – 3 seconds         5 – 15 seconds              permanent?
                                    (without rehearsal)
```

Attention is the gate between sensory memory and working memory. Rehearsal is a loop that leaves working memory and comes back into it.

**Reading it.**
1. **Stimuli** (everything on screen and in the speakers) enter **sensory memory**, which holds 3–7 units for only 0.5–3 seconds.
2. Only what the player gives **attention** to passes into **working memory** (7–9 units, 5–15 seconds unless rehearsed). The rest is forgotten.
3. **Rehearsal** (repeating, practising) keeps an item alive in working memory.
4. Rehearsed items are **encoded** into **long-term memory** and can be **retrieved** later.

**Worked example.** A tutorial pop-up lists 12 button commands for 4 seconds. Working memory holds 7–9 units, so at least 3 of the 12 are lost at once. With no practice, the rest fade within 5–15 seconds. Teaching one command and making the player use it five times (rehearsal) gets it into long-term memory.

### 6.2 Design questions from the model (slide 34)

**Slide wording.** "How much information do you want to present? Too much information can cause cognitive overload." "How do you let the player rehearse? E.g., Mario's jump, Link's Magnesis (Zelda: BoTW), etc." "The progress of the flow channel."

**Slide examples and what they illustrate.**
- **Mario's jump**: one verb, used thousands of times. It is rehearsed so much that it moves to long-term memory and the player stops thinking about it.
- **Link's Magnesis** (the screenshot shows Link lifting a metal block with the rune inside a shrine, source polygon.com): the game gives one new ability and immediately gives a small room that can only be solved with it. That is designed rehearsal.
- The flow-channel graph is repeated on this slide to make the link: rehearsal raises skill (moves the player right), so challenge can then be raised. This is "introduce skills one at a time, let player master them" from slide 29.

### 6.3 Attention and the five cognitive domains (slides 35–36)

**Slide wording (slide 35).** "Information processing model is not perfect (because we are human, not machine)." "Attention plays a very important role in how our memory works." "Human cognition is more than memory."

**The hidden demo on slide 35.** In the bottom-left corner the slide asks "Did anyone notice this?" beside a random string, "89RBkGnD", printed on the footer bar. My reading of the slide: it is a live attention test. Most of the class does not see the string, because attention is on the diagram. It proves the point: stimuli that do not get attention never reach working memory.

★ **Five key cognitive domains (slide 36), each with the slide's genre:**

| Cognitive domain | Slide's example genre |
|---|---|
| Planning & Strategy | "Realtime strategy games (RTS)" |
| Calculation & Problem Solving (using working memory) | "Puzzle and adventure games" |
| Concentration (i.e., attention) | "Games in every genre seek for the players' attention!" |
| Speed & Accuracy (e.g., psychomotor speed & accuracy) | "First person shooter, sports games, etc." |
| Remembering (in long-term memory) | "RPG and adventure games" |

**Memory hook.** "**P**layers **C**an **C**oncentrate, **S**hoot, **R**emember": Planning, Calculation, Concentration, Speed, Remembering.

This table is useful for the horror-puzzle question: a chase uses Speed & Accuracy, a puzzle uses Calculation & Problem Solving with working memory. Asking for both at once competes for the same small working memory.

### 6.4 Attention design (slides 37–38)

**Slide wording (slide 37).**
- "Although huge information are entering through our five senses, we can focus on a small amount of information at a time."
- The cocktail-party example: at a party you focus on your partner and are unaware of the other voices, but your attention can be shifted (lost) very easily.
- "For a game designer - develop an **attention map** that the game requires, e.g., how many helicopters, paratroopers, tanks, missiles are presented at any one time that calls for the attention of the player!"
- "Nowadays many large studios use quantitative methods (e.g., eye gaze data) to study players' attention."

**Slide example (slide 38).** A real-time strategy screenshot (it looks like Age of Empires II; the slide does not name it) with eight labels, each with the question the player must keep asking:

| On screen | Question for the player |
|---|---|
| Farmers | progress? |
| Buildings | states? |
| Walls | conditions? |
| Soldiers | objectives? |
| Knights | orders? |
| Enemy (on the minimap) | intention? |
| Terrain (on the minimap) | where am I? |
| Resources (command panel) | management? |

Theory point: this is an attention map. Eight things already sit at the 7–9 unit limit of working memory, which is why RTS games feel demanding and why their interface needs care.

### 6.5 Nested tooltips (slide 39)

**Slide wording.** "Showing the right information at the right time." "Particularly, allow the user to quickly access the information or hints if they need/want it."

**Slide example.** Two interface screenshots from a grand-strategy game (they look like Victoria 3; the slide does not name it). Hovering over "Texas" opens a tooltip; a highlighted word inside that tooltip ("Taxation") opens a second tooltip that explains it. Theory point: the screen stays light by default (low cognitive load), and the detail is one hover away for players who want it.

**Extra example (beyond the slides).** Dead Space shows the health bar on the character's back and ammo on the gun, so the player never looks away to a corner of the screen. That is attention design in a horror game.

**Use it in an analysis answer.** "Working memory holds only 7–9 units for 5–15 seconds without rehearsal. This screen/tutorial asks the player to track N things at once, so it risks cognitive overload. Fix: reduce what is shown at one time, show information when it is needed (nested tooltips), teach one skill at a time and let the player rehearse it."

---

## Part 7 — Interactive storytelling, choices and convexity (slides 40–50)

> **In plain words.** Stories in games must let players act, but you cannot write endless branches. So designers use a diamond shape: one choice, many choices, then one again. The exam asks you to judge a choice or a story structure.
>
> **Words in this part.** *interactive storytelling* = a story the player takes part in. *meaningful choice* = a choice the player believes has real consequences. *perceived* = noticed or believed by the player. *convexity* = a diamond shape: one choice, many, then one. *sub-goal* = a smaller goal on the way to the main goal. *orthogonal* = different in kind, not only in amount. *hollow, obvious, uninformed* = the three weak natures of choice. *dramatic, weighted, immediate, long-term* = four strong natures of choice. *melodrama* = over-the-top, forced emotion. *branching tree* = a story map that splits again and again. *leaf* = an end point of a tree.

### 7.1 Interactive storytelling (slides 40–41)

**Slide wording (slide 40).**
- "Storytelling has long history, but interactive storytelling can differ critically from traditional linear modes - how to 'reveal the details'"
- "Story, character and choice can add emotional association and strengthen reaction"
- "Blend storytelling with design early"
- "Use experienced interactive writers"
- ★ "**'Do, don't show'** - let players experience story through interaction"
- "Make it personal by having players make key choices and events that affect them"

**The slide's pictures: three ways a game delivers story.** The three screenshots are labelled **Cinematics**, **In-game dialogue**, **In-game item with story** (a letter the player picks up and reads). They are dark horror scenes; they look like Resident Evil 2, and the slide does not name the game.

**In plain words.** Film says "show, don't tell". Games go one step further: "do, don't show". The player should *do* the story event, not watch it.

**Slide example (slide 41): how much writing a story game needs.**
- **The Outer Worlds**: "about 600,000 words of spoken dialogue"; "comparable to 'War and Peace'".
- **Disco Elysium**: "The full script … is over 1,000,000 words"; "Around 70 hours of reading for average person". (Check: 1,000,000 words / 70 h ≈ 14,300 words per hour ≈ 238 words per minute, a normal reading speed.)
- Theory point: interactive stories are expensive because every branch must be written. This sets up the next question: how many branches can you afford?

**Extra example (beyond the slides).** In Brothers: A Tale of Two Sons each thumbstick controls one brother. Late in the game one stick has nothing left to control. The player feels the loss through the controller. That is "do, don't show".

### 7.2 Meaningful choices ★ (slide 42)

**Slide wording.** "Meaningful choices are **perceived by the player** as having significant consequences to the game goal (which can either be set by the game designer or the player)." "Some choices may not have actual consequences (but it can hardly be perceived by the player as so)."

The key word, underlined on the slide, is *perceived*. What counts is what the player believes while choosing.

**The slide's two diagrams:**

```
 No choices:             o ------> o ------> o ------> o

 Meaningless choices:      .---.     .---.     .---.
                         o       o       o       o        two roads, but they rejoin at once
                           '---'     '---'     '---'      and nothing differs afterwards
```

**Extra example (beyond the slides).** Telltale's The Walking Dead shows "Clementine will remember that" after a dialogue choice. Many of those branches rejoin soon after, but the player perceives the choice as heavy. This is the slide's second bullet in action.

### 7.3 Should we give as many choices as possible? (slides 43–44)

> **How to read this.** The number of endings is (options per step) to the power of (number of steps). Here 3¹⁰ means 3 multiplied by itself 10 times, which is 59,049. That is too many to write. To avoid it, designers end most branches with "die", and the choices become traps. So the answer to the slide's question is no.

**The question on the slide.** "Shall we make as many choices as possible (i.e., creating a lot of completely different paths to win)?"

**The slide's diagrams.** Slide 43 shows a tree that keeps branching: 1 node → 3 nodes → 6 nodes. Slide 44 shows the same idea with outcomes written on the leaves:

```
                        .---> o  Die
                 .---> O
          .---> O       '---> O  Win
         /       '---> o  Die
  start O
         \       .---> O ------> o  Die
          '---> O
                 '---> o  Die
```

**What the pictures say.** There are two problems with a pure tree.
1. **Explosion.** The number of endings grows as (choices per step) to the power (number of steps). With 3 options at each of 10 steps you would need 3¹⁰ = 59,049 different endings. Nobody can write that (remember the 1,000,000 words of Disco Elysium).
2. **Win-or-die.** To keep the tree small, designers make most branches end in death. On slide 44 four leaves say "Die" and one says "Win". The choices are then not real choices; they are traps.

So the answer to the slide's question is **no**.

### 7.4 Convexity ★★ (slides 45–47, 50)

> **How to read this.** Read the diamond from left to right. First, one choice at the start. Second, it widens into many routes. Third, all routes return to one sub-goal. The big dot is the "better" route, but every route still arrives. In a chain of diamonds, A is a narrow point (fixed order, boss, intense learning, rapid difficulty rise). B is a wide part (any order, trial and error, slower rise).

**Slide wording (slide 45).** Title: "Classic Game Design - the Use of Convexity". "Starts with a single choice, widens to many choices, returns to a single choice." "Instead of making win-or-die choices, ask the player making 'better' choices."

**The slide's diagram (a diamond). Draw this:**

```
                    o
                  /   \
                o --- o --- o
              /         \     \
   START   O              O --- O   SUB-GOAL (to next level)
              \         /     /
                O --- O --- o
                  \       /
                    o

   one choice  -->  many choices  -->  one choice again
   O (capital; a filled dot on the slide) = the "better choice" route.
   o (small; an empty dot) = other routes.  Every route still reaches the sub-goal.
```

**In plain words.** Let the paths spread out, then pull them back to one point. No route kills the player; some routes are just better (more loot, less damage, faster). The designer only writes one next level, because everyone arrives at the same sub-goal.

**Slide example: FTL: Faster Than Light (slide 46).** "Choices are made for each jump in a sector to maximize profit and minimize risk." "Choices are made for each jump at the exit of the current sector." The left screenshot is the **Beacon Map**: many stars inside one sector, with dotted lines to the beacons you can jump to next. The right screenshot is the **Sector Map**: a lattice of sectors (Civilian, Hostile, Nebula) that starts at one node on the left and ends at one node on the right. Theory point: FTL is convexity at two scales. Inside a sector you enter at one beacon, choose freely among many, and must leave by the one exit. Across the game the sector map itself is a diamond. Choices are about "better" (profit vs risk), not win-or-die.

**Convexity qualities (slide 47).**
- "Go from one to many, then back to one"
- "Can be a level, an act, an episode"
- "Can be any kind of choice: Geography, weapons, tools, skills, technologies, quests"
- "Many games are chains of convexities (linear story with flexibility)"

```
   A      B       A       B       A       B       A
   *---< o o o >--*---< o o o o >-*---< o o o o >-*
   A = narrow point (red dot on the slide): fixed order, everyone passes here
   B = wide part: "any order" choices
```

★ **Convexities in game structure (slide 50).**
- "Give the player choice but not an infinitely expanding set of choices"
- "Mix of some 'any order' choices (B) and some in fixed order (A), blending freedom with linear storytelling"
- "**Intense learning at (A)** - fighting the big boss, learn new skills, need a lot of practice, hard to get through (careful design here!)"
- "**Trial and Error at (B)** - characteristics of each choice, exploring alternatives, collecting different resources, etc."

**Link to flow (slide 29).** The same A and B letters label the difficulty curve: A = rapid difficulty increase (the boss at the narrow point), B = slower increase (exploring in the wide part). So a chain of convexities automatically gives the wavy, tense-and-release difficulty line.

**Extra example (beyond the slides).** Mega Man 2: choose the eight robot masters in any order (B, trial and error to find which weapon beats which boss), then everyone goes through Dr Wily's fortress in fixed order (A, intense).

### 7.5 Characteristics of choices ★ (slides 48–49)

**Slide wording (slide 48), "Nature of choices":**

| Nature | Slide's definition | Example (mine, extra) |
|---|---|---|
| Hollow | "lacking consequence" | Two dialogue lines that get the same reply |
| Obvious | "leaves no choice to be made" | A sword with +10 damage vs one with +2 and nothing else |
| Uninformed | "arbitrary decision" | "Left door or right door?" with no clue |
| Dramatic | "strongly connects to feelings" | Save your companion or the village |
| Weighted | "good and bad in every choice" | Heavy armour: more defence, slower rolling |
| Immediate | "effects are immediate" | Throw the grenade now |
| Long-term | "effects over extended period" | Which skill tree to invest in |
| Orthogonal | "choices distinct from each other" | Stealth build vs mage build vs tank build |

**Memory hook.** "**HOU** are weak, **DWILO** are strong": **H**ollow, **O**bvious, **U**ninformed are the three natures to avoid; **D**ramatic, **W**eighted, **I**mmediate, **L**ong-term, **O**rthogonal are the natures to design in. (The slide lists the eight without sorting them; the sorting follows from the definitions.)

**Slide wording (slide 49), "Well-designed choice":**
- "Often desirable and undesirable effects" (that is, weighted)
- "Should relate to player goals"
- "Balanced against neighboring choices" — but "Too much weight to every choice is melodrama"
- "Orthogonal choices - distinct from others" — "Not just 'shades of grey'"

**Use it in an analysis answer.** Test the choice with four questions: (1) Does the player *perceive* a significant consequence for their goal? (2) Which of the eight natures is it? If hollow, obvious or uninformed, say so and fix it (add a consequence, add a trade-off, add information). (3) Are the options orthogonal or only shades of grey? (4) Does the structure branch forever or return to one point (convexity)?

---

## Part 8 — Play equity (slides 51–53)

> **In plain words.** If one player always loses, that player quits. Everyone needs to win often enough to keep playing. Designers use matchmaking or catch-up items, and the exam asks you to name both.
>
> **Words in this part.** *play equity* = everyone wins often enough to keep playing. *matchmaking* = pairing players of similar skill. *matching algorithm* = steps a computer follows to pair players. *K/D* = kills divided by deaths, a skill score. *FPS* = first-person shooter game. *catch-up item* = a random item that helps whoever is behind. *blue shell* = the Mario Kart item that hits the leader. *rubber-band AI* = computer cars that slow down or speed up to stay close to you. *feedback loop* = a system whose result changes its next result.

**The problem.** In any game with a winner, somebody loses. If the same person always loses, they stop playing, and then the winner has nobody to play with.

### 8.1 Play equity for rats (slide 51)

**Slide wording.** Title: "Play equity (fair play?) for rats". "Rats are highly social animals, social research for rats can be applied to humans." "Rats play by wrestling." The research is by "a famous researcher, Jaak Panksepp":
- "If there is a big rat and small rat, the small rat may invite the big rat to play"
- "It is very likely that the bigger rat and beat the smaller rat"
- "If you pair the rats repeatedly… ★ The big rat has to let the small rat win at least **30%** of the time, else the small rat will no longer invite the big rat to play"

★ Conclusion in bold on the slide: "**People hate losing all the time, even if it is expected.**"

### 8.2 Play equity for FPS: matchmaking (slide 52)

**Slide wording.** "How can we keep the game fun for all players?" "Use a **matching algorithm** to pair players with a similar skill level." "You can use features such as K/D (kill/death ratio)." "This also relates to flow theory."

**Slide example.** A screenshot of Apex Legends and a chart from EA's matchmaking article titled "Players skill distribution": a bell curve of all players with a narrow band marked "This match" and a line "Your team" inside it. Theory point: the match is built from players close to your own skill, so the challenge matches your skill. That is the flow channel applied to multiplayer.

### 8.3 Play equity for kart racing: the blue shell (slide 53)

**Slide wording.** "Use a randomized item to occasionally defeat the best player." "Winning (or losing) all the time is not fun, this design also relates to flow theory." Under the picture: "The hated blue shell is a designed item to address play equity."

**Slide example.** Mario Kart. The blue shell flies to the racer in first place and knocks them over. Theory point: the leader hates it, but it gives everyone behind a chance, so the weaker players keep playing (the small rat keeps inviting the big rat).

**Two tools, compared:**

| Tool | Slide example | How it gives equity | Fits when |
|---|---|---|---|
| Matchmaking | Apex Legends | Only similar-skill players meet | Large online player pool |
| Random catch-up item | Mario Kart blue shell | The best player is occasionally pulled back | Friends of mixed skill in one room |

**Extra example (beyond the slides).** Racing games often use "rubber-band AI": computer cars slow down when you are far behind and speed up when you are far ahead. (Extra term: these are *negative feedback loops*, systems that shrink the gap between leader and trailer. The opposite, a *positive feedback loop*, makes the leader stronger and stronger, as in Monopoly.)

**Use it in an analysis answer.** "New or weak players lose almost every time. By play equity they will stop playing (Panksepp's rats needed about 30% wins). Fix with skill-based matchmaking (K/D) or a catch-up mechanic (blue shell). Both keep the player's challenge near their skill, which is flow theory."

---

## Part 9 — History of video games (slides 54–65)

> **In plain words.** This part is a list of dates, names and numbers, so it feeds the multiple-choice questions. The story: games boomed, crashed in 1983, and were saved by Nintendo's new framing. Later, hardware power lost to price and new customers.
>
> **Words in this part.** *oscilloscope* = a screen that draws electric signals. *arcade* = a public place with coin-operated games. *console* = a machine you plug into a TV to play games. *cartridge* = a plastic game card you plug into a console. *VCS* = Video Computer System, Atari's console. *licence* = paid permission to use a name or film. *third-party* = made by a company other than the console maker. *NES / Famicom* = Nintendo's console, with Japan and North America names. *R.O.B.* = Robotic Operating Buddy, a toy robot sold with the NES. *Seal of Quality* = Nintendo's mark for approved games. *CD-ROM* = a disc that stores data. *N64 / PS1 / PS2 / PS3* = game consoles from Nintendo and Sony. *MB* = megabyte, a unit of data size. *Blue Ocean Strategy* = find new customers instead of fighting rivals.

Slide 54: "History of Video Games — Or at least some interesting parts of it". This section is facts, so it is MCQ material. Learn the table.

| Slide | Topic | Facts on the slide |
|---|---|---|
| 55 | **Tennis for Two** | "Generally credited as the first video game." October 18, **1958**, by American physicist **William Higinbotham** and technician Robert V. Dvorak. (Picture: a round oscilloscope screen.) |
| 56 | Arcade boom and first home consoles | "Commercialization began with coin-operated arcades and dedicated home systems, culminating in the Golden Age of Arcade Games." **Space Invaders (1978)**, **Pac-Man (1980)**. |
| 57 | Atari domination | Atari Video Computer System (**VCS**), **September 1977**: "a landmark home video game console that popularized **cartridge-based** gaming". |
| 58 | ★ Atari video game burial (the crash) | "Because of the game boom, everyone is making a game (with poor quality)." Atari games on the market: **100 in June 1982 → more than 400 by December 1982**. **E.T. the Extra-Terrestrial** (Atari 2600): designer Howard Scott Warshaw had "roughly **five weeks**"; Atari paid **$20–25 million** for the movie licence. US video game revenue "dropped **97%** from $3.2 billion in 1983 to roughly $100 million by 1985". "Truckloads of Atari games are secretly buried in **New Mexico**, USA." |
| 59 | Nintendo | Founded in **1889**. Doing well in Japan with the **Famicom**. Strict publishing control: "(1) No games can be adapted to other consoles for **two years** (2) developer can only publish **5 games per year**". |
| 60 | ★ Nintendo's revival | By 1983 North America "want nothing to do with video games"; shops would not stock them. Nintendo "rebrands video game as '**entertainment system**'", so the localized Famicom becomes the **NES**. Adds gadgets like **R.O.B.** (Robotic Operating Buddy) "to pitch that the NES is a high-end toy". Caps the number of third-party games per year and promotes its "**Seal of Quality**". |
| 61 | Nintendo vs Sony | The two worked together on a CD-ROM add-on ("PlayStation") for the Super Nintendo. Nintendo president **Hiroshi Yamauchi**, worried Sony would control CD licensing and software revenue, "pivoted to **Philips** in **1991**—prompting Sony to build its own standalone PlayStation console". Nintendo kept cartridges because it controlled their production and licensing. "This leads to the N64 and Sony Playstation." |
| 62 | N64 vs PS1: cartridge vs disc | "Discs are not necessarily better than cartridges." Cartridges: **faster read speeds**. Discs: **greater storage** (650 MB vs 64 MB for an N64 cartridge) and **much cheaper** (US$1 per disc vs US$15 to over US$30 per cartridge). |
| 63 | Nintendo losing market share | **NES 90%**, **N64 23%**, **GameCube 10%**. "It is generally agree that N64 is more powerful than PS1 and that Gamecube is more powerful than PS2." (Chart of units sold: NES 61.9M, Game Boy 118.7M, SNES 49.1M, N64 32.9M, GameCube 21.7M, Game Boy Advance 81.5M.) |
| 64 | ★ Blue Ocean Strategy | "Nintendo (led by **Satoru Iwata**) used a Blue Ocean Strategy with the **Wii and DS** by targeting **non-gamers** and creating uncontested market space instead of competing head-to-head on high-end graphics and raw processing power." |
| 65 | PS2 and PS3 | "PS2 was very successful because of its built-in **DVD player**. Many people bought PS2 because it was a cheap DVD player." Sony tried the same with the PS3's built-in **blu-ray** player; it "didn't work this time because PS3 was too expensive". |

Checks: (3.2 − 0.1) / 3.2 = 96.9% ≈ 97%. 650 / 64 ≈ 10, so a disc held about ten times an N64 cartridge.

**What the history teaches (my summary, for analysis answers).**
- The 1983 crash: a flood of rushed, poor games destroys player trust. Quality control matters (hence the Seal of Quality and the yearly cap).
- NES as "entertainment system" with a toy robot: this is **framing** (Part 3) used in marketing. Same product, different frame.
- More powerful hardware did not win (N64 vs PS1, GameCube vs PS2). Cost, storage and the games mattered more.
- Blue Ocean: find players nobody is serving.

**Timeline hook.** 1958 Tennis for Two → 1977 Atari VCS → 1978 Space Invaders → 1980 Pac-Man → 1982 E.T. → 1983–85 crash → NES revival → 1991 Nintendo drops Sony for Philips → N64 vs PS1 → Wii and DS.

---

## Part 10 — The MDA framework ★★★ (Lecture 4 slides 54–66 and 87–100; not in the Lecture 12 slides)

> **In plain words.** MDA splits a game into rules (Mechanics), what happens in play (Dynamics) and the feelings players get (Aesthetics). A designer builds the rules, but a player feels the feelings first. So you decide the target feeling first and work backwards. This is the biggest topic for the exam.
>
> **Words in this part.** *MDA* = Mechanics, Dynamics, Aesthetics, a way to analyse games. *mechanics* = the in-game rules, data and algorithms. *dynamics* = what happens at run time when rules meet the player. *aesthetics* = the emotional responses the player gets, not the graphics. *run-time* = while the game is running. *algorithm* = a list of steps a computer follows. *back-propagate* = work backwards from the goal to the rules. *framework* = a structure that guides how you think. *sensation, fantasy, narrative, challenge, fellowship, discovery, expression, submission* = the eight kinds of fun. *landmark* = a tall, visible place that attracts the player.

MDA is taught in Lecture 4 ("MDA Framework — A formal way of understanding game design"). It is placed here because it was examined in both 2023-24 and 2025-26, and the Lecture 12 theories are the reasons you give inside an MDA answer.

### 10.1 What it is

**Slide wording (Lec 4 slide 55).** "MDA stands for Mechanics, Dynamics and Aesthetics. It is a framework by academics + game designer. Its purpose is to provide a framework to analyze games better."

**The starting idea (Lec 4 slide 56).** "A game is a like a product. Produced by the game developer/designer, consumed by the player. BUT, a key idea is that, unlike food, movies and music, their consumption is **unpredictable**." The picture is: Designer —creates→ **Game** ←consumes— Player.

**In plain words.** A film plays the same way for everyone. A game does not: each player presses different buttons, so each gets a different experience. The designer cannot write the experience directly. The designer can only write rules and hope they produce the right experience. MDA is a way to reason about that gap.

**The breakdown (Lec 4 slides 57–58).** "To make the consumption better to understand, MDA breaks it into components": Rules → System → "Fun". "The following are the design counterparts, which is where we can actually try to make changes and make estimation": Mechanics → Dynamics → Aesthetics.

```
   what the player consumes:    Rules    --->   System   --->   "Fun"
                                  |               |               |
   what the designer works on:  MECHANICS --->  DYNAMICS --->  AESTHETICS
```

★ **The three definitions (Lec 4 slide 59). Learn these word for word:**

| Layer | Slide wording | In plain words | Zelda: Breath of the Wild example (Lec 4 slide 63) |
|---|---|---|---|
| **M**echanics | "the in-game components, i.e. data representation and algorithm" | The rules, numbers and systems the designer codes | "the player can fight enemy with weapon, the weapon will break" |
| **D**ynamics | "run-time behavior of mechanics acting on player's input and other mechanics' output" | What actually happens during play when rules, player and other rules meet | "the weapon may break during a fight" (my elaboration: so the player swaps weapons, picks up enemy weapons, saves the good ones) |
| **A**esthetics | "the desirable emotional responses evoked in the player, given the dynamics" | The feelings the player ends up with | "evoke intense/shock feeling in the player, creating challenge" |

Also on slide 59: "MDA believes the content of a game is its **behavior, not the media**. Of course, the media aid in the behavior. Thus, the key is to design the game system to build behavior via interaction." So "aesthetics" in MDA does not mean graphics. It means emotion.

### 10.2 The two directions ★

> **How to read this.** The top arrow shows the designer's order: Mechanics make Dynamics, and Dynamics make Aesthetics (M → D → A). The bottom arrow shows the player's order: first the feeling, then the behaviour, and only later the rules (A → D → M). To design, go backwards. First decide the feeling. Second predict the dynamics that create it. Third write the mechanics for those dynamics.

```
        DESIGNER works this way  ------------------------------->
     +-------------+        +-------------+        +--------------+
     |  MECHANICS  | -----> |  DYNAMICS   | -----> |  AESTHETICS  |
     |   (rules)   |        |  (system    |        |  (emotion,   |
     |             |        |  behaviour) |        |    "fun")    |
     +-------------+        +-------------+        +--------------+
        <-------------------------------  PLAYER experiences this way
```

- The **designer** can only touch the mechanics. Mechanics create dynamics, and dynamics create aesthetics: M → D → A.
- The **player** meets the game from the other end: first the feeling (A), then the behaviour that causes it (D), and only later, if ever, the underlying rules (M): A → D → M.
- (The two "views" are stated in the original MDA paper by Hunicke, LeBlanc and Zubek, 2004. The lecture shows the same idea with the Designer–Game–Player picture on slide 56 and the back-propagation picture on slide 61.)

★ **Back-propagate the design (Lec 4 slide 61).** Because the player judges the game by the aesthetic, design backwards:
1. "You should first define what is 'fun' in your game" (the picture circles Aesthetics: "Decide this first!")
2. "Then predict what kind of dynamics will generate this type of fun"
3. "Then design the specific mechanics that will create such a dynamics"
4. "So that the mechanics, will drive the dynamics which create the aesthetics you *aim for*"

```
            Backpropagate          Backpropagate
            .-----------.          .-----------.
            v           |          v           |
       MECHANICS ---> DYNAMICS ---> ( AESTHETICS )  <-- decide this first!
```

### 10.3 The eight kinds of fun ★ (Lec 4 slide 60)

"In the MDA paper, it breaks down fun and gameplay with more fine-grained vocabulary":

| # | Aesthetic | Slide wording | Example (mine, extra) |
|---|---|---|---|
| 1 | Sensation | "Game as sense-pleasure" | Beat Saber, a jump scare in a horror game |
| 2 | Fantasy | "Game as make-believe" | Being a witcher in The Witcher 3 |
| 3 | Narrative | "Game as drama" | The Last of Us |
| 4 | Challenge | "Game as obstacle course" | Dark Souls, Tetris |
| 5 | Fellowship | "Game as social framework" | Among Us, an MMO guild |
| 6 | Discovery | "Game as uncharted territory" | Breath of the Wild, Subnautica |
| 7 | Expression | "Game as self-discovery" | Minecraft building, character creation |
| 8 | Submission | "Game as pastime" | Animal Crossing, an idle game |

**Memory hook.** "**S**ome **F**ans **N**ever **C**omplain; **F**riends **D**iscover **E**very **S**ecret" → Sensation, Fantasy, Narrative, Challenge, Fellowship, Discovery, Expression, Submission.

In an exam answer, never write only "it is fun". Name which of the eight, or name a specific emotion (fear, tension, relief, curiosity).

### 10.4 The lecture's case studies

**Flower (Lec 4 slides 64–66).** Aesthetics: "immerse, calm and relax the player in a natural landscape". Mechanics: "Control the wind." The slide then lists mechanics with question marks: "Level up system? Spells? Resource management? Time limitation? High score?" My reading of the slide: these are common mechanics that would create dynamics of pressure and optimising, which fight the calm aesthetic, so they do not belong. Quote on the slide from Jenova Chen: "we like to make things very fun, but fun does not always help the emotion you want to deliver". Theory point: a mechanic is not good or bad by itself. It is good if its dynamics serve the chosen aesthetic. **This is exactly the logic of the horror-puzzle exam question.**

**Zelda open world (Lec 4 slides 87–100).** Target aesthetic: "A sense of freedom, discovery, fulfillment of curiosity, while making progress". The design was iterated by checking dynamics against that aesthetic:

| Mechanic tried | Dynamic that appeared | Verdict against the aesthetic |
|---|---|---|
| Fully open map | "You can go anywhere, lack progress" | Fails "making progress" |
| A few landmark towers as lures | Players are "stuck at a linear path, forced to follow the towers", an "invisible but obvious guide rope" | "Destroys the sense of free exploration" |
| "More, but smaller landmarks", each with a different short-term reward | Players change their priority by current needs | Exploration *and* progress: kept |
| Terrain "Triangle rule" | New landmarks are revealed as the view changes, without overwhelming | Supports discovery |
| A powerful enemy; rain that makes climbing impossible | Players are scared away or "consider different routes" | Variety of routes |

### 10.5 A recipe for any "use MDA to judge feature X" question

> **How to read this.** Follow six steps in order. First, name the target emotion of the game. Second, state your assumptions about the feature. Third, list the mechanics (the rules it adds). Fourth, describe the dynamics (what players will do) and give a theory as the reason. Fifth, name the emotion that results and compare it with step one. Sixth, give a verdict and one change that would flip it.

1. **State the target aesthetic** of the game in one phrase (horror: fear, tension, vulnerability, then relief).
2. **State your assumptions** about how the feature works. The exam allows this, and the answer depends on it.
3. **Mechanics**: list the rules the feature adds (two or three concrete ones).
4. **Dynamics**: describe what players will actually do when those rules meet the rest of the game. Use a theory from Parts 2–8 as the reason (flow, working memory, loss aversion, reinforcement, choice, play equity).
5. **Aesthetics**: say which emotion results, and compare it with the target from step 1.
6. **Verdict** (good or bad), plus one sentence on what change to the mechanics would flip the verdict. That shows you understand back-propagation.

---

## Part 11 — Extra toolbox (extra, beyond the slides)

> **In plain words.** These are common design words that are not on the slides. Each links to a slide idea. You can mention them in passing, but the slide theory is what the examiner expects.
>
> **Words in this part.** *core loop* = the short cycle of actions repeated all game. *dynamic difficulty adjustment* = the game changes difficulty while you play. *negative feedback loop* = a system that helps whoever is behind. *positive feedback loop* = a system that helps whoever is ahead. *variable reward schedule* = rewards that come after an unpredictable number of actions. *intrinsic motivation* = playing because the activity itself is rewarding. *extrinsic motivation* = playing for an outside prize. *self-determination theory* = people are motivated by competence, freedom and connection. *Bartle's player types* = four kinds of players: achievers, explorers, socialisers, killers. *emergent gameplay* = behaviour the designer did not script. *juice* = extra shake, sound and sparkle that makes actions feel good. *onboarding* = how a game teaches its first skills. *lens* = a question you use to inspect a design.

None of the terms below are on the Lecture 12 slides. They are common game design vocabulary. Each is tied to the nearest slide idea so that you can use the slide's theory and mention the common name in passing.

| Term (extra) | One-line meaning | Nearest slide idea |
|---|---|---|
| Core loop | The short cycle of actions the player repeats all game | Monster Hunter's hunt → gather → craft cycle (slide 31) |
| Dynamic difficulty adjustment (DDA) | The game changes its difficulty while you play, based on how you are doing | Keeping the player in the flow channel (slides 27–30) |
| Negative feedback loop | A system that helps whoever is behind, so gaps shrink | Blue shell, play equity (slide 53) |
| Positive feedback loop | A system that helps whoever is ahead, so gaps grow | The opposite of play equity; the big rat always winning (slide 51) |
| Variable reward schedule ("Skinner box") | Rewards arrive after an unpredictable number of actions; very habit-forming | Reinforcement and "(addiction?)" (slide 32) |
| Intrinsic vs extrinsic motivation | Playing because the activity itself is rewarding vs playing for an outside reward (points, prizes) | "Autotelic experience" in flow (slide 26); rewards in reinforcement (slide 32) |
| Self-determination theory | People are motivated when they feel competence, autonomy and relatedness | Flow's "sense of personal control"; GEQ items "I felt competent", "I felt connected to the other(s)" |
| Bartle's player types | Achievers, Explorers, Socialisers, Killers | The eight kinds of fun: Challenge, Discovery, Fellowship (Lec 4 slide 60) |
| Risk and reward | Bigger reward for accepting bigger danger | FTL "maximize profit and minimize risk" (slide 46); weighted choices (slide 48) |
| Emergent gameplay | Behaviour the designer did not script, arising from rules interacting | Dynamics in MDA; "consumption is unpredictable" (Lec 4 slide 56) |
| Game feel / "juice" | Extra feedback (shake, sound, particles) that makes actions satisfying | Sensation in the eight kinds of fun; immersion engages the senses (slide 24) |
| Onboarding / tutorial | How the game teaches its first skills | "Start with relatively low level of challenge"; rehearsal (slides 27, 34) |
| Lenses | Questions a designer asks to inspect a design, from Jesse Schell's *The Art of Game Design: A Book of Lenses* (on the course reading list) | Each theory in this lecture can be used as a lens |

---

## How this gets examined

### Q1 (2025-26, 5 marks). In your own words, explain what the MDA framework is in the context of game design.

**Plan for 5 marks:** what MDA is and why it exists (1), the three layers each with an example (3), the two directions and how it helps (1). Add the diagram.

**Model answer.**

MDA stands for Mechanics, Dynamics and Aesthetics. It is a framework for analysing and designing games. Its starting point is that a game is made by a designer and consumed by a player, but, unlike a film or music, the way it is consumed is unpredictable because the player interacts with it. MDA therefore splits a game into three linked layers.

1. **Mechanics** are the in-game components: the rules, data and algorithms that the designer builds. Example: in Zelda: Breath of the Wild every weapon has durability and breaks after a number of hits.
2. **Dynamics** are the run-time behaviour that appears when the mechanics react to the player's input and to each other. Example: a sword breaks in the middle of a fight, so the player switches weapon, picks up the enemy's club, and saves strong weapons for bosses.
3. **Aesthetics** are the emotional responses the dynamics evoke in the player. Example: shock, tension and a sense of challenge. MDA gives finer words for "fun": sensation, fantasy, narrative, challenge, fellowship, discovery, expression and submission.

```
        DESIGNER'S VIEW  ------------------------------------->
     +-------------+        +-------------+        +--------------+
     |  MECHANICS  | -----> |  DYNAMICS   | -----> |  AESTHETICS  |
     | rules, data,|        | behaviour   |        | emotions the |
     | algorithms  |        | at run time |        | player feels |
     +-------------+        +-------------+        +--------------+
        <-------------------------------------  PLAYER'S VIEW
```

The designer can only change the mechanics; mechanics produce dynamics, and dynamics produce aesthetics (M → D → A). The player sees the game from the other side: the player first feels the aesthetics, then notices the dynamics, and only then the rules (A → D → M).

MDA helps in two ways. When designing, we decide the target aesthetic first and back-propagate: predict which dynamics will create that feeling, then design the mechanics that create those dynamics. When analysing, we can trace a bad experience back to the rule that causes it, and judge any feature by asking whether its dynamics support the target aesthetic.

### Q2 (2023-24, 1 mark). Explain what the MDA framework is and how it can help us with game design.

**Model answer (two sentences are enough for 1 mark).**

MDA breaks a game into Mechanics (the rules and algorithms), Dynamics (the run-time behaviour when players use those rules) and Aesthetics (the emotions evoked in the player). It helps because the designer can decide the target emotion first and work backwards to the dynamics and mechanics that produce it, and can trace a problem in the player's experience back to the mechanic that causes it.

### Q3 (2025-26, 5 marks). A horror game where monsters always try to chase you has puzzle elements (search for objects in a room, combine objects to solve a puzzle). From the MDA framework, explain why a puzzle element is good or bad. You may make assumptions about how the puzzle works.

**How to score.** Either side can earn full marks. The marks are for (a) stating assumptions, (b) reasoning mechanics → dynamics → aesthetics, and (c) comparing the resulting aesthetic with what a horror game wants. Pick one side, argue it fully, and finish with one sentence that admits the other side. Do not write "it depends" with no verdict.

**Target aesthetic of a horror chase game (use in both answers):** fear, tension and vulnerability while hunted, then relief on escape. In MDA's vocabulary: Sensation and Challenge, with Narrative and Discovery as support.

#### Answer A: the puzzle is GOOD

*Assumptions.* The monster keeps hunting while I search, but it needs time to reach me (it is slowed by doors and can lose me when I hide). The puzzle is short: find three objects in one room and combine two of them. Objects I have collected are kept.

*Mechanics.* Searching a drawer takes about two seconds of holding a button. Objects go into an inventory. Two objects can be combined. The combined object unlocks the exit. The monster uses pathfinding to reach the player and makes footstep sounds that get louder as it approaches.

*Dynamics.* Without the puzzle the best strategy is simply to keep running, which is one flat activity. With the puzzle the player must stop in a dangerous place and turn away from the door to search. The player splits attention between the drawers and the footsteps, and keeps making a weighted choice: "one more drawer, or hide now?". Tension rises as the monster gets closer and is released when the exit opens. This is the "tense and release" cycle of flow theory: the search is a slower stretch between chase spikes, so the difficulty line is wavy and stays inside the flow channel. Because unfinished progress is at stake, loss aversion makes each second of searching feel expensive.

*Aesthetics.* Fear and vulnerability become stronger, because the puzzle pins the player in place while the threat approaches. The player also gets Challenge of a second kind (problem solving on top of speed), Discovery from searching the room, and strong relief and achievement when the puzzle is solved. These match the target aesthetic.

*Verdict.* Under these assumptions the puzzle is good: its dynamics feed the fear and give the game pacing. It would become bad if the puzzle were long or the monster gave no breathing space.

#### Answer B: the puzzle is BAD

*Assumptions.* The monster never stops and reaches the player within a few seconds. The puzzle needs careful thought: reading clues and remembering which objects combine. If caught, the player dies and the room resets.

*Mechanics.* The same search, inventory and combine rules; a monster that always chases; death resets the room's puzzle state.

*Dynamics.* A puzzle uses the cognitive domain "calculation and problem solving", which runs on working memory. Working memory holds only about 7–9 units, and for only 5–15 seconds without rehearsal. A chase uses a different domain, "speed and accuracy", and it interrupts every few seconds. So each time the player flees, the half-solved puzzle drops out of working memory: this is cognitive overload. Players respond with behaviour the designer did not want. They run the monster in circles around a table to buy a few seconds, or they accept death and learn the room by trial and error. Every death repeats the same search and takes away progress, and by loss aversion that loss is felt strongly. Challenge is far above skill, which is the anxiety zone of the flow channel, where players give up. If the designer avoids this by freezing the monster while the puzzle screen is open, the threat disappears and there is ludonarrative dissonance: a deadly monster that politely waits.

*Aesthetics.* The player feels frustration and annoyance, not fear. After several deaths the monster is familiar and stops being scary. The puzzle has replaced the horror aesthetic with irritation.

*Verdict.* Under these assumptions the puzzle is bad: its dynamics fight the target aesthetic. It would become good if puzzles were short and progress were kept.

#### Balanced conclusion (use as your last lines for either side)

MDA says a mechanic is not good or bad by itself; it is judged by whether its dynamics produce the aesthetic we decided on first. A search-and-combine puzzle supports horror when it forces short, risky pauses that build tension and then releases it. It harms horror when it demands long thinking under a non-stop chase, because working memory overloads and fear turns into frustration. So I would keep the puzzle and back-propagate from "fear, then relief" to the mechanics: short puzzles, collected objects kept after death, hiding places, and a monster arrival time slightly longer than the fastest solve time. I would confirm it with a playtest using the GEQ items "I felt frustrated" and "I felt challenged".

### Q4 (2023-24 and 2025-26 style, 2 to 4 marks). "Look at this screenshot and name four techniques the game probably uses, and where."

The examiner rejects generic answers such as "C# coding", "3D models", "textures" or "Unity". Each technique must be a named method from the course, tied to a place in the picture.

#### Method

1. **Scan the picture in four layers**, far to near: (a) sky and horizon, (b) terrain, water, roads, buildings, plants, (c) characters, enemies, vehicles, effects, (d) screen overlay (glow, fog, UI).
2. **For each thing you see, ask five questions.** How was its *shape* made (procedural generation, curves)? How does it *move* (animation)? How is it *lit and coloured* (shader)? How does it *decide* (AI)? How does it *touch* other things (physics)?
3. **Pick four techniques from different categories.** One world-building, one animation or shader, one AI, one physics is a safe spread.
4. **Write each one in the same shape:**

```
<Named technique> — <which object, where in the screenshot> — <the visual clue> — <how it works, one clause>.
```

Example: "Screen-space reflection — the wet road in the foreground — the neon signs are mirrored on it — the shader ray-marches the depth buffer to find the reflected pixel."

5. Use "probably" as the question does. For 2 marks, the technique and the place are enough; for 4 marks, add the clue or the one-clause mechanism.

#### Checklist of specific techniques (what to look for)

| Technique | Look for this in the screenshot | Taught in |
|---|---|---|
| **World building and procedural generation** | | |
| Bezier curves / splines | Smooth curved roads, rails, rivers, race tracks, cables | Lec 2, Lec 6 |
| Procedural road mesh along a curve (vertices, triangles, UVs) | A road of constant width with a repeating lane texture following a curve | Lec 6 |
| Perlin noise height map | Natural rolling hills and mountains with no visible repetition; bands of sand, grass, rock, snow by height | Lec 6, Lab W4, Lab W6 |
| Voxel chunks | A world made of cubes; square block edges; terrain ending in a straight wall at view distance | Lec 6, Lab W6 |
| Marching cubes | Smooth terrain that can be dug, with caves and overhangs | Lec 6 |
| Texture atlas | Many small tile or block textures of the same resolution | Lec 6 |
| Wave function collapse | Tile-based towns or dungeons whose pieces always fit their neighbours | Lec 6 |
| L-system | Branching trees and plants | Lec 6 |
| **Animation** | | |
| Skeletal animation (rig and skinning) | Any character or animal bending at joints | Lec 2 |
| Blend tree / animation state machine | A character between walk and run, or leaning into a turn | Lec 2, Lab W3 |
| Blend shapes | Facial expressions, talking mouths, character-creator face sliders | Lec 2 |
| Inverse kinematics | Feet flat on a slope or stairs, a hand on a ledge or door handle, a head turned to a target | Lec 2, Lec 10 |
| Motion capture | Very lifelike human movement, especially in cutscenes | Lec 2 |
| **Shaders and rendering** | | |
| Toon (cel) shader with outline | Flat colour bands instead of smooth shading; black outlines | Lec 7, Lec 3 |
| Normal map | Bricks, rock or armour that look bumpy under light on a flat surface | Lec 3 |
| Level of detail (LOD) | Distant objects that look simpler than near ones | Lec 3 |
| Tessellation / displacement | Close-up ground or walls with real geometric bumps | Lec 3 |
| Billboards | Far trees, grass tufts, health bars or name tags that face the camera | Lec 1 |
| Skybox | Sky, clouds, sun, far mountains that are clearly backdrop | Lec 1 |
| Particle system | Fire, smoke, sparks, rain, snow, dust, magic | Lec 1 |
| Depth-texture fog or water | Far objects fading to a fog colour; water darker where it is deeper; soft shoreline | Lec 7, Lab W10 |
| Screen-space (screen-based) reflection | Reflections on water, wet streets or polished floors of things that are on screen | Lec 7 |
| Reflection probe | Static reflections on shiny objects that do not include moving characters | Lec 7 |
| Decal shader | Bullet holes, blood, tyre marks, graffiti, road markings laid over surfaces | Lec 7 |
| Triplanar projection | Cliffs and steep terrain with no stretched texture | Lec 7 |
| Vertex-shader grass animation | Fields of grass or leaves bending in wind | Lec 7 |
| Fur shader | Fuzzy animals or carpets with layered shells | Lec 7 |
| Alpha blending | Glass, water surface, ghosts, smoke | Lec 7 |
| Bloom (post-processing, HDR) | A soft glow around lamps, the sun, neon, magic | Lec 7 |
| Deferred rendering | Many small dynamic lights in one scene (night city, many torches) | Lec 3 |
| Baked lightmap | Soft, detailed indoor lighting on static scenery | Lec 3 |
| Ray tracing / ray marching | Accurate mirror reflections and soft shadows; volumetric clouds | Lec 11 |
| **AI** | | |
| A* pathfinding | Enemies, NPCs or cars taking sensible routes around obstacles | Lec 9, Lab W11 |
| Navigation mesh | Characters walking over irregular 3D ground, ramps, bridges | Lec 9, Lab W11 |
| Finite state machine | An enemy with clear modes: patrol, alert ("!"), chase, attack | Lec 9 |
| Behaviour tree | Enemies or companions with layered priorities (take cover, flank, heal) | Lec 9, Lab W12 |
| Utility system | Simulation agents choosing by needs (hunger, fun), as in The Sims | Lec 9 |
| Sight cone and hearing | Stealth indicators, detection meters, cones on a minimap | Lec 9 |
| Flow field | Huge crowds or armies streaming to one goal; AI cars on a racing line | Lec 9 |
| **Physics** | | |
| Colliders (capsule for a character; box, sphere, convex hull for props) | A character standing on ground and stopped by walls | Lec 1, Lec 10 |
| Ray cast | Crosshair target, bullet hit point, "Press E" prompt, highlighted block | Lec 11, Labs |
| Rigid body dynamics | Crates, barrels, debris tumbling | Lec 10 |
| Cloth simulation (spring-mass) | Capes, flags, skirts, hair moving | Lec 10 |
| Voronoi fracture | Glass or walls broken into irregular shards | Lec 10 |
| **General knowledge; I did not find these named in the slide text** | | |
| Shadow mapping, light probes, ragdoll physics, flocking (boids; named in the syllabus) | Sharp dynamic shadows; moving characters lit by baked light; limp bodies after defeat; flocks of birds or fish | Use only as a spare answer |

#### Practice answer 1: a city builder (Cities: Skylines)

Assume the screenshot shows a curved highway ramp beside a river, with traffic, trees, and buildings out to the horizon.

1. **Bezier curves** — the curved roads and the highway ramp. Each road segment is a Bezier curve set by control points; the road mesh is generated by sampling points along the curve, taking the tangent at each, and placing vertices half a road-width to the left and right, with UVs repeating the lane texture.
2. **Height-map terrain** — the hills and the river valley. The ground is a grid mesh whose vertex heights come from a height map (noise such as Perlin, then sculpted); colour changes with height from sand at the shore to grass to rock.
3. **A\* pathfinding on the road graph** — the cars queuing on the ramp. Each vehicle searches the road network (intersections as nodes, road segments as edges) for a low-cost route; jams form where many routes share one edge.
4. **Level of detail and billboards** — the distant buildings and trees near the horizon. Far objects are drawn with simpler meshes or flat camera-facing images, so thousands fit in view.

Spare answers: depth-based water colour and screen-space reflection on the river; a utility system for citizens choosing where to live and work; a skybox for the sky.

#### Practice answer 2: an open-world action RPG (The Legend of Zelda: Breath of the Wild)

Assume the screenshot shows Link on a grassy hill above an enemy camp with a campfire, with pale mountains and a glowing shrine in the distance.

1. **Toon (cel) shader with outline** — Link and the enemies. Lighting is discretized into a few flat bands instead of a smooth gradient; the outline is made by pushing a second copy of the mesh outward along flipped normals and drawing it black.
2. **Vertex-shader grass animation** — the field of grass on the hill. The vertex shader moves the grass vertices with a wave over time, so the blades sway with no skeleton and no physics.
3. **Depth-based fog and LOD** — the far mountains, which look pale and simple. The shader reads the depth texture and blends distant pixels toward the fog colour; far terrain uses lower-detail meshes.
4. **Sight-cone sensing with a state machine or behaviour tree** — the enemies around the campfire. Each enemy idles until Link enters its sight cone or makes noise, then switches to alert, chase and attack, using a navigation mesh with A\* to path around rocks. (Lecture 9 notes that Zelda BOTW has such a sight system.)

Spare answers: skeletal animation with a blend tree for Link's walk-to-run; inverse kinematics keeping his feet on the slope; a capsule collider on Link; a particle system for the campfire; bloom on the glowing shrine; cloth simulation on the paraglider; a skybox.

#### Practice answer 3: a voxel sandbox (Minecraft)

Assume the screenshot shows a hillside with trees and a cave mouth, a zombie nearby, and the crosshair on one outlined block.

1. **Voxel chunks** — the whole terrain. The world is a 3D grid of block types stored in chunks (World → Chunks → Voxels); for each chunk a mesh is built that adds a cube face only where a solid block touches air.
2. **Perlin noise** — the shape of the hills and the layers in the cliff. A noise value at (x, z) gives the column height; blocks far below the surface are stone, the next few are dirt, the top one is grass.
3. **Texture atlas** — the faces of the blocks. All block textures sit in one image; each face's UVs select one tile, so the game avoids loading many separate textures.
4. **Ray cast** — the outlined block under the crosshair. A ray from the camera along the view direction is tested against the voxels; the first solid block within reach is selected, and the hit face tells where a new block would be placed.

Spare answers: A\* pathfinding on the block grid and a finite state machine (wander, chase, attack) for the zombie; box (AABB) colliders for the player and mobs; separate vertices per face so each cube face has its own normal and is lit correctly; depth fog at the render distance to hide chunk loading; camera-facing billboards for block-breaking particles.

### Q5 (2023-24, short question). Social impact of games.

The Lecture 12 slides touch this only on slide 32 ("Predictable and manipulable behaviours (addiction?)") and slides 21–23 (Blizzard wanting players to log off). A short answer built from the slides, with general knowledge added:

- **Negative:** reinforcement makes behaviour predictable and manipulable, so reward loops can lead to addiction and over-long play (slide 32). Designers can respond, as World of Warcraft did by rewarding rest (slide 23). (General knowledge: random paid rewards resemble gambling.)
- **Positive:** the information processing model is "often used in the design of serious games, e.g., games for learning" (slide 33); games exercise the five cognitive domains (slide 36); multiplayer games build social connection, which the GEQ social presence module measures (slide 5).

### Five practice questions: "analyse this design with theory X"

These have not appeared yet. They follow the pattern of the horror question: a short scenario, then "analyse using …".

#### Practice 1: flow theory

*Level 1 of a platformer teaches the jump. Level 2 introduces the double jump, the wall jump and the dash together and ends with a boss. 60% of players quit during level 2. Analyse with flow theory and propose a redesign.*

**Model answer.** In level 1 the player is at A1 on the flow graph: low skill, low challenge, inside the flow channel. Level 2 raises the challenge sharply while skill has not grown, so the player moves straight up to A3, the anxiety zone, where players "feel anxiety concerning poor performance" and give up. The level breaks three of the slide's rules: "gradually increase challenge", "not so fast as to induce frustration", and "introduce skills one at a time, let player master them". It also overloads working memory, because three new moves arrive with no rehearsal.

Redesign: split level 2 into three short levels, each teaching one move in a safe room first (rehearsal, like the Magnesis shrine in Zelda), followed by an easy stretch with coins and weak enemies (a "B", slower increase). Put the boss last as the "A" spike that needs all three moves, and make sure the player can beat it ("let the player achieve the goal"). The difficulty line becomes wavy and stays inside the channel.

```
 Challenges
(High)  ^                   /    >  /
        |  ANXIETY        /    ~  /
        |               /   ~ ~ /
        |     A3      /    ~  /         A1 -> A3 : old level 2 (straight up, players quit)
        |      ^    /   ~ ~ /
        |      |  /   ~   /             ~~~>     : new design, small waves that stay
        |      |/  ~ ~  /                          inside the channel
        |     /|  ~   /
        |   /  A1   /           BOREDOM
(Low) 0 | /       /
        +--------------------------------------------> Skills
        0 (Low)                             (High)
```

#### Practice 2: loss aversion and framing

*A mobile RPG has "fatigue": after two hours of play in a day, XP gain is cut by 50%. Reviews are angry. The studio still wants to discourage very long sessions. Analyse and redesign without changing the numbers.*

**Model answer.** Players treat the normal XP rate as theirs. Fatigue takes half of it away, so it is framed as a loss. By loss aversion, the pain of a loss is stronger than the pleasure of an equal gain, and "giving something then taking away" is worse than never giving it. So the rule causes anger even though it is mild.

Flip the design, as World of Warcraft did. Make the lower rate the default and present the first two hours as a "well-rested bonus: +100% XP". The numbers are identical:

```
 Old frame: normal 100 XP, fatigued 100 × (1 − 0.5) = 50 XP
 New frame: base    50 XP, rested    50 × (1 + 1.0) = 100 XP
```

Now the player sees a gain, and logging off to get the bonus back is rewarded (reinforcement: rewards give more of the behaviour).

#### Practice 3: ludonarrative dissonance

*In an open-world game, the cutscenes present the hero as a paramedic who has sworn to protect life. In free play, the fastest way to earn money is to run over pedestrians and collect their wallets. Analyse and give two fixes.*

**Model answer.** The narrative says the hero protects people. The gameplay rewards harming them, and by reinforcement theory a reward produces more of that behaviour. Gameplay and story are in conflict: this is ludonarrative dissonance (Clint Hocking, 2007). The player feels cognitive dissonance and reduces it either by ignoring the money (changing behaviour) or by deciding the story does not matter (changing belief), which wastes the writing.

Fix 1, change the mechanics: remove the wallets, subtract score for every civilian hurt and pay well for fast, safe ambulance runs. This is what Sleeping Dogs does with its cop score ("−5 innocent hurt"). Fix 2, change the narrative: write the hero as a morally grey character for whom such acts are believable. Fix 1 is better here because it keeps the intended story and uses rewards and punishments to make the player act like the character.

#### Practice 4: choices and convexity

*A narrative game has 10 chapters. At the end of each chapter the player picks one of 3 options, and each option leads to a completely different next chapter. The team cannot write that much, so most branches now end with "you died". Analyse.*

**Model answer.** A pure branching tree explodes:

```
 endings            = 3^10 = 59,049
 chapters to write  = 1 + 3 + 3^2 + … + 3^9 = (3^10 − 1) / (3 − 1) = 29,524
```

That cannot be built (Disco Elysium needed over 1,000,000 words for one story). Cutting branches with death turns the choices into win-or-die traps. They are uninformed and, after a reload, hollow, so they are not meaningful choices.

Use convexity: each chapter starts at one point, widens into three routes, and returns to one sub-goal at the chapter's end. Only 10 chapters with 3 routes each (30 route sections) are needed. Make the routes "better or worse", not "win or die": each should be weighted (a gain and a cost) and orthogonal (for example a stealth route, a fighting route and a talking route). Carry a few results forward (who survived, which item was found) so the player perceives real consequences. The chapter ends are the fixed "A" points for bosses and key story scenes; the routes are the "B" parts for exploration. FTL uses exactly this shape.

#### Practice 5: play equity

*An online one-versus-one fighting game matches players at random. New players win 5% of their first 20 matches, and 70% of them uninstall within a week. Analyse and suggest two mechanics.*

**Model answer.** 5% of 20 matches is 1 win. Play equity says "people hate losing all the time, even if it is expected": in Panksepp's rat study the weaker rat had to win at least 30% of the time (6 of 20) or it stopped inviting the stronger rat to play. In flow terms, the challenge is far above the newcomers' skill, so they are in the anxiety zone and give up.

Mechanic 1: a matching algorithm that pairs players of similar skill, using a statistic such as win rate or K/D, as Apex Legends does. Mechanic 2: a catch-up mechanic for casual modes, for example a comeback boost for the player who is far behind, the same idea as Mario Kart's blue shell. Experts will dislike the catch-up mechanic ("the hated blue shell"), so ranked play should rely on matchmaking alone.

---

## Common mistakes

1. **Saying "aesthetics" means graphics.** In MDA it means the emotional response. "MDA believes the content of a game is its behavior, not the media."
2. **Mixing up mechanics and dynamics.** "There are lockers the monster cannot see into" is a mechanic (a rule). "Players hide in lockers when they hear footsteps" is a dynamic (behaviour at run time).
3. **Writing "it is fun" as the aesthetic.** Name one of the eight kinds or a specific emotion.
4. **Judging a feature with no assumptions.** The horror question explicitly allows assumptions. Without them you cannot describe dynamics.
5. **Reversing the two views.** Designer: M → D → A. Player: A → D → M. Design by deciding A first and back-propagating.
6. **Swapping immersion and presence.** Immersion = system. Presence = user.
7. **"People are risk-averse."** Only for gains. For losses they are risk-seeking: they "gamble to avoid a loss".
8. **Saying WoW changed the XP numbers.** "The systems are exactly the same. They flipped the design." Only the framing changed.
9. **Swapping A2 and A3 on the flow graph.** A2 = skill rose, challenge did not = boredom (right of the channel). A3 = challenge rose, skill did not = anxiety (above the channel). Also check the axes: skills horizontal, challenges vertical.
10. **Drawing the ideal difficulty as a straight line.** The slide says wavy: tense and release.
11. **Defining a meaningful choice by its real consequences.** The slide says *perceived* consequences.
12. **"More branches make a better story game."** The lecture's answer is no; use convexity.
13. **Swapping A and B in convexity.** A = narrow point, fixed order, boss, intense learning, rapid difficulty increase. B = wide part, any order, trial and error, slower increase.
14. **Swapping the memory numbers.** Sensory: 3–7 units, 0.5–3 s. Working: 7–9 units, 5–15 s without rehearsal.
15. **Calling the blue shell bad design.** It is "a designed item to address play equity".
16. **Wrong names.** Ludonarrative dissonance: Clint Hocking, 2007. Flow: Csikszentmihalyi. Rat play: Jaak Panksepp. Blue Ocean at Nintendo: Satoru Iwata. Dropping Sony for Philips: Hiroshi Yamauchi, 1991.
17. **"Discs beat cartridges on everything."** Cartridges read faster. Discs hold more (650 MB vs 64 MB) and cost less (US$1 vs US$15–30+).
18. **"Pong was the first video game."** The slide credits Tennis for Two, 1958.
19. **Generic screenshot answers.** "C#", "3D models" and "textures" score nothing. Name the technique and the place.
20. **Saying all GEQ modules are filled in after play.** The in-game module is used at intervals during play.

---

## Check yourself

**Questions**

1. (MCQ) Which GEQ module can be used at intervals during play? (a) Core (b) Social presence (c) Post-game (d) In-game
2. (MCQ) "The technical quality of a virtual environment and a system's ability to engage a user's senses" defines: (a) presence (b) immersion (c) flow (d) involvement
3. (Calculation) A chest offers "300 gold for certain" or "70% chance of 500 gold, 30% chance of nothing". Compute the expected value of the gamble. Which option do most players take, and what is the behaviour called? What changes if the two options are "lose 300 for certain" or "70% chance to lose 500"?
4. (Short) Name the three ways a person reduces cognitive dissonance.
5. (MCQ) Who coined "ludonarrative dissonance", and when? (a) Csikszentmihalyi, 2000 (b) Clint Hocking, 2007 (c) Jaak Panksepp, 1998 (d) Satoru Iwata, 2006
6. (Short) What does Sleeping Dogs do to keep its gameplay consistent with its undercover-cop story?
7. (Short) In the disease experiment, why are Choice A and Choice C the same? Why do people choose differently?
8. (Short) A player's skills have improved but the game's challenge has stayed the same. Where is the player on the flow graph, which label is it (A1–A4), and what should the designer do?
9. (MCQ) Which is NOT one of the six effects of flow on slide 26? (a) Merging of action and awareness (b) A distortion of temporal experience (c) Heightened reflective self-consciousness (d) A sense of personal control
10. (Short) Give the two conditions of flow.
11. (Short) Give the capacity and duration of sensory memory and of working memory.
12. (Short) Define a meaningful choice in the slide's words. Which word is underlined?
13. (Calculation) A story has 12 decision points with 2 options each. How many endings does a pure tree need? How many route sections does a chain of 12 convexities with 2 routes each need, and how many endings?
14. (MCQ) In "Convexities in Game Structure", the points marked A are: (a) any-order choices with trial and error (b) fixed-order points with intense learning, such as a big boss (c) bonus levels (d) meaningless choices
15. (Short) Name the three weak natures of choice and the five strong ones.
16. (MCQ) In Panksepp's study, the big rat must let the small rat win at least: (a) 10% (b) 30% (c) 50% (d) 70% of the time.
17. (Short) Give the two play-equity tools on the slides and the example game of each.
18. (MCQ) US video game revenue fell from $3.2 billion in 1983 to about $100 million by 1985. This is a drop of about: (a) 50% (b) 75% (c) 90% (d) 97%
19. (Short) Classify each as mechanic, dynamic or aesthetic: (i) "Enemies drop health globes when killed." (ii) "Players fight aggressively to stay alive." (iii) "The player feels bold and powerful."
20. (Short) Name four specific techniques you would expect in a screenshot of a third-person character standing in the rain on a neon-lit street at night, and say where.

**Answers**

1. **(d) In-game.** The other modules "are applied after the game".
2. **(b) Immersion.** It refers to the system. Presence is the user's feeling of "being there".
3. EV = 0.7 × 500 + 0.3 × 0 = **350 gold**, which is more than 300. Most players still take the sure 300: **risk aversion**. With losses, the gamble's EV is −350, worse than −300, yet most people gamble: they are **risk-seeking to avoid a loss** (loss aversion).
4. Change the **behaviour** (action), change the **belief**, or **rationalise** the conflict (change how the action is perceived).
5. **(b) Clint Hocking, 2007.**
6. It scores both roles. A **cop score** falls when you hurt innocents ("−5 innocent hurt") and a **triad score** rises for good fighting ("+15 counter"), so the mechanics reward acting like an undercover cop.
7. Saving 400 of 1200 means 800 die, which is Choice C. People choose differently because of **framing**: A is worded as a gain ("save"), so people take the sure thing; C is worded as a loss ("die"), so people gamble on D.
8. Right of the channel, in **boredom**: **A2**. Raise the challenge (new enemy, boss, new skill to learn) to move up to A4.
9. **(c).** The slide says "A *loss* of reflective self-consciousness".
10. **Optimal challenge** (a perceived capability to meet the demands) and **high motivation**.
11. Sensory memory: **3–7 units, 0.5–3 seconds**. Working memory: **7–9 units, 5–15 seconds without rehearsal**. (Long-term: "infinite?", "permanent?")
12. "Meaningful choices are **perceived by the player** as having significant consequences to the game goal (which can either be set by the game designer or the player)." The underlined words are "perceived by the player".
13. Pure tree: 2¹² = **4,096 endings**. Convexities: 12 × 2 = **24 route sections** and **1 ending** (every diamond returns to a single point).
14. **(b).** B is the wide, any-order, trial-and-error part.
15. Weak: **Hollow, Obvious, Uninformed**. Strong: **Dramatic, Weighted, Immediate, Long-term, Orthogonal**. (HOU / DWILO.)
16. **(b) 30%.**
17. A **matching algorithm** by skill (K/D) in an FPS: Apex Legends. A **randomized item** that occasionally defeats the best player: the blue shell in Mario Kart.
18. **(d) 97%.** (3.2 − 0.1) / 3.2 = 0.969.
19. (i) **Mechanic**: a rule in the code. (ii) **Dynamic**: behaviour that emerges when players meet the rule. (iii) **Aesthetic**: the emotion. (This is Diablo's health-globe fix from Lecture 4.)
20. Any four named techniques with places, for example: **screen-space reflection** on the wet road (neon signs mirrored in puddles); a **particle system** for the rain and splashes; **bloom** around the neon signs and street lamps; **skeletal animation with a blend tree** for the character's stance, with **inverse kinematics** placing the feet on the kerb; **deferred rendering** for the many coloured lights; a **capsule collider** on the character; **cloth simulation** on the coat; a **decal shader** for puddles and graffiti on the walls.


# Question Bank — BI5 Data Mining and Their Applications (2): Clustering, Association Rules, Recommender Systems

> **Source:** lecture note 10 and the slides. **Contents:** 40 MCQ · 25 True/False · 15 short questions · 4 long questions · 6 understanding questions.
> **How to use:** cover the answers. Do one section, mark it, and reread the note part named in the answer for every lost mark.
> **Numbers:** all data sets here are new. Every calculated answer was checked with a Python script. Final answers are given to 2 decimal places. Words in "quotation marks" are slide wording.

---

## Section A — Multiple choice (40 questions, 1 mark each)

### A1. Clustering and k-means (slides 2–16)

**1.** Which statement gives the key objective of the k-means algorithm?
- A. To find rules of the form X → Y that meet a minimum support and a minimum confidence
- B. To organize data into clusters with high intra-cluster similarity and low inter-cluster similarity
- C. To organize data into clusters with low intra-cluster similarity and high inter-cluster similarity
- D. To predict a missing rating from the ratings of similar users

**2.** According to the slides, the two most popularly used clustering techniques are
- A. k-means (agglomerative) and hierarchical (divisive)
- B. k-means (supervised) and hierarchical (unsupervised)
- C. the Elbow method (divisive) and the Silhouette method (agglomerative)
- D. k-means (divisive) and hierarchical (agglomerative)

**3.** K-means is "a classic example" of an expectation maximization (EM) algorithm. Which pairing is correct?
- A. E step: pick K random centroids. M step: assign each point to the nearest centroid.
- B. E step: move each centroid to the average of its points. M step: assign each point to the nearest centroid.
- C. E step: assign each point to the nearest centroid. M step: move each centroid to the average of its points.
- D. E step: compute the SSE. M step: choose K at the elbow.

**4.** A customer is the point (2, 3). A centroid is at (5, 7). What is the Euclidean distance between them?
- A. 5
- B. 7
- C. 25
- D. 3.5

**5.** The centroids are c1 = (2, 2) and c2 = (8, 9). A customer is the point (6, 5). In the assignment step, the customer goes to
- A. c1, because its distance to c1 is 5.00 and that is the smaller distance
- B. c1, because its squared distance to c1 is 20
- C. c2, because its distance to c2 is 5.00
- D. c2, because its distance to c2 is 4.47, which is smaller than 5.00

**6.** A cluster holds three points: (2, 4), (4, 6) and (6, 2). After the update step, its centroid is
- A. (4, 6)
- B. (4, 4)
- C. (12, 12)
- D. (6, 6)

**7.** An analyst runs k-means on 5,000 loyalty-card customers. After the sixth iteration, no customer moves to a different cluster. What should the analyst do?
- A. Stop, because the algorithm has converged
- B. Add one more cluster and continue
- C. Continue until the SSE becomes zero
- D. Pick K new random centroids and start again

### A2. Choosing K, applications and limitations (slides 17–28)

**8.** One-dimensional data. Cluster 1 = {1, 3, 5} with centroid 3. Cluster 2 = {10, 12} with centroid 11. What is the SSE?
- A. 6
- B. 8
- C. 10
- D. 2

**9.** A retailer runs k-means for several values of K and gets these SSE values: K = 2 → 800; K = 3 → 420; K = 4 → 150; K = 5 → 135; K = 6 → 125. Which K does the elbow method select?
- A. 2
- B. 6
- C. 3
- D. 4

**10.** Which of these is NOT given on the slides as a limitation of k-means?
- A. The number of clusters must be specified
- B. It needs labelled training data
- C. It has problems when the "true" clusters have differing sizes, densities and non-globular shapes
- D. The presence of outliers can skew the results

### A3. Association rules: the definitions (slides 29–33)

**11.** "Frequency of occurrence of an itemset" is the slide definition of
- A. support count (σ)
- B. support (s)
- C. confidence (c)
- D. a frequent itemset

**12.** A bakery has 40 transactions. The itemset {bread, butter} appears in 10 of them. What is the support of {bread, butter}?
- A. 10
- B. 0.40
- C. 0.25
- D. 4.00

**13.** A noodle shop has 200 orders. 50 orders contain wonton noodles. 30 orders contain both wonton noodles and lemon tea. What is the confidence of the rule {wonton noodles} → {lemon tea}?
- A. 0.15
- B. 0.60
- C. 0.25
- D. 1.67

**14.** The rules {tea} → {cake} and {cake} → {tea} are mined from the same transactions. Which statement is correct?
- A. They always have the same support and the same confidence
- B. They have different support but the same confidence
- C. They have different support and different confidence
- D. They have the same support, but their confidence can be different

### A4. The mining task and its size (slides 34–40)

**15.** The two-step approach to mining association rules is
- A. frequent itemset generation, then rule generation
- B. rule generation, then frequent itemset generation
- C. candidate generation, then hash-tree building
- D. the assignment step, then the update step

**16.** A kiosk sells d = 5 different items. How many possible candidate itemsets are there (the slide's 2^d)?
- A. 10
- B. 25
- C. 32
- D. 180

**17.** A data set has 50 transactions. The minimum support is 30%. An itemset is frequent if it appears in at least how many transactions?
- A. 30
- B. 15
- C. 20
- D. 35

**18.** To speed up support counting, an analyst stores the candidate itemsets in a hash tree. Each transaction is then matched only against the candidates in the buckets it hashes to. Which strategy from the slides is this?
- A. Reduce the number of candidates (M)
- B. Reduce the number of transactions (N)
- C. Decouple the support and confidence requirements
- D. Reduce the number of comparisons (NM)

### A5. The Apriori principle and algorithm (slides 41–57)

**19.** In a tea shop's data, the itemset {lemon, milk} is found to be infrequent. By the Apriori principle, which itemset can be skipped without counting?
- A. {lemon}
- B. {milk}
- C. {lemon, milk, sugar}
- D. {lemon, sugar}

**20.** "Support of an itemset never exceeds the support of its subsets." The slides call this
- A. the anti-monotone property of support
- B. the Apriori principle
- C. the self-join rule
- D. the minimum confidence requirement

**21.** The frequent 2-itemsets are L2 = {PQ, PR, PS, QR}. After the join step and the prune step, which candidate 3-itemset is left?
- A. {P, Q, S}
- B. {P, Q, R}
- C. {P, R, S}
- D. {Q, R, S}

### A6. Rule generation (slides 58–62)

**22.** A frequent itemset contains 5 items. How many candidate association rules can be generated from it?
- A. 10
- B. 25
- C. 32
- D. 30

**23.** From the frequent itemset {W, X, Y, Z}, the rule WXY → Z fails the minimum confidence. Which rule can be pruned without calculating its confidence?
- A. WX → YZ
- B. WXZ → Y
- C. XYZ → W
- D. WYZ → X

### A7. Recommender systems: value and types (slides 63–78)

**24.** From the provider's point of view, recommendations help to "sell more diverse items". Which term do the slides attach to this?
- A. Cold start
- B. Serendipity
- C. Long tail
- D. Information overload

**25.** "Tell me what's popular among my peers" is the slogan of
- A. content-based recommendation
- B. collaborative filtering
- C. knowledge-based recommendation
- D. hybrid recommendation

**26.** A Hong Kong property website asks each visitor for a budget, a district and a minimum flat size. It then uses rules and constraints to list the flats that fit. Which type of recommender is this?
- A. Collaborative filtering
- B. Content-based
- C. Non-personalized
- D. Knowledge-based

**27.** A streaming site looks at the genre and the actors of the films a member liked. It recommends other films with the same genre and actors. It does not use other members' ratings. Which type of recommender is this?
- A. Content-based
- B. Collaborative filtering
- C. Knowledge-based
- D. Non-personalized

**28.** Which pairing of recommender type and shortcoming matches the slides' comparison table (CF vs. CB vs. KB)?
- A. Collaborative filtering — requires explicit knowledge engineering
- B. Content-based — sparsity of ratings and cold start
- C. Content-based — over-specialization
- D. Knowledge-based — over-specialization

**29.** A food-delivery app ranks restaurants by average rating. Restaurant X has an average of 5.0 from 2 ratings. Restaurant Y has an average of 4.8 from 350 ratings. X is shown first. Which issue of "averages" is this?
- A. Cold start for new users
- B. Uncertainty and size of data
- C. Over-specialization
- D. Too much exploration

**30.** A music app always shows the same top-10 songs and never tries any other song. According to the slides, what is the risk of too much exploitation?
- A. "We may omit some very good items"
- B. "We present poor items needlessly"
- C. The rating matrix becomes more sparse
- D. Explicit knowledge engineering is required

### A8. Collaborative filtering (slides 79–106)

**31.** Which approach "utilizes the entire user-item database to generate predictions directly, i.e., there is no model building"?
- A. Matrix factorization
- B. A Restricted Boltzmann Machine
- C. Knowledge-based recommendation
- D. kNN, the memory-based approach

**32.** User-based CF. The active user's average rating is 3. Neighbour N1 has similarity 0.6, rated the target item 5, and has an average rating of 4. Neighbour N2 has similarity 0.4, rated the target item 2, and has an average rating of 3. What is the predicted rating?
- A. 3.80
- B. 3.00
- C. 3.20
- D. 3.60

**33.** Which statement about Pearson correlation (user-based CF) and adjusted cosine similarity (item-based CF) is correct?
- A. Both subtract a user's average rating. Pearson compares two users across items; adjusted cosine compares two items across users.
- B. Pearson subtracts the user's average; adjusted cosine subtracts the item's average.
- C. Pearson compares two items; adjusted cosine compares two users.
- D. Pearson can be negative, but adjusted cosine is always between 0 and 1.

**34.** A user gave item X a rating of 2. This user's average over all of his or her ratings is 4. The average rating of item X over all users is 3. In the adjusted cosine formula, the adjusted value of this rating is
- A. −1
- B. −2
- C. +2
- D. +1

**35.** Item-based CF. A user rated item i1 as 5 and item i2 as 2. The similarities to the target item p are sim(i1, p) = 0.8 and sim(i2, p) = 0.2. What is the predicted rating for p?
- A. 3.50
- B. 4.00
- C. 7.00
- D. 4.40

**36.** An online shop with millions of customers calculates all pair-wise item similarities in advance, as Amazon.com did in 2003. Which reason from the slides supports this?
- A. User similarities are more stable than item similarities
- B. Item-based filtering solves the scalability problem by itself
- C. Item similarities are supposed to be more stable than user similarities
- D. Pre-computing removes the need for rating data

### A9. Ratings, sparsity, models and evaluation (slides 107–137)

**37.** A bookshop treats every purchase as a positive rating. A customer buys a cookbook as a gift for a friend. Which problem of implicit ratings does this show?
- A. One cannot be sure whether the user behaviour is correctly interpreted
- B. Users are not always willing to rate many items
- C. The rating scale is not fine enough
- D. Implicit ratings need additional effort from the user

**38.** A new member joins a film site and has rated nothing yet. Which is a "straightforward approach" from the slides for this cold-start problem?
- A. Use a larger neighbourhood of 20 to 50 users
- B. Apply case amplification
- C. Switch from Pearson correlation to adjusted cosine similarity
- D. Ask (or force) the member to rate a set of items

**39.** In the slides' RBM movie example, a new user likes Gladiator and Titanic. Which hidden unit is activated, and which film is recommended?
- A. The Sci-Fi/Fantasy unit; Avatar
- B. The Oscar-winners unit; LOTR 3
- C. The Oscar-winners unit; Glitter
- D. The Sci-Fi/Fantasy unit; Harry Potter

**40.** A film app recommends a documentary to a member. She did not expect it, and she is pleasantly surprised by it. Which evaluation metric is the "ability of the system to suggest items that are both unexpected and pleasantly surprising"?
- A. Novelty
- B. Coverage
- C. Serendipity
- D. Confidence

### Answers — Section A

| Q | Answer | Why it is right | Why the tempting wrong option is wrong | Note part |
|---|---|---|---|---|
| 1 | B | Slide wording: "high intra-cluster similarity and low inter-cluster similarity". Points inside one cluster are alike; different clusters are unlike. | C swaps "high" and "low". A is association rule mining. D is collaborative filtering. | Part 1 |
| 2 | D | "The most popularly used clustering techniques are k-means (divisive) and hierarchical (agglomerative)." | A swaps the two labels. C names the two ways to choose K; they are not clustering techniques. | Part 1 |
| 3 | C | E = "find the expected point associated with a cluster" (assign the points). M = "improve the estimation of the cluster" (update the centroid). | B swaps E and M. A: picking K random points is step 1; it is done once, before the E–M loop. | Part 1 |
| 4 | A | √((5 − 2)² + (7 − 3)²) = √(9 + 16) = √25 = 5. | C (25) is the squared distance, before the square root. B (7) adds 3 + 4 without squaring. | Part 1 |
| 5 | D | To c1: √(16 + 9) = 5.00. To c2: √(4 + 16) = √20 = 4.47. The point goes to the nearest centroid, c2. | A has the right distance to c1, but 5.00 is the larger one. B: 20 is the squared distance to c2, not to c1. | Part 1 |
| 6 | B | Centroid = average of the points: x = (2 + 4 + 6)/3 = 4; y = (4 + 6 + 2)/3 = 4. | C adds the values but forgets to divide by 3. A is just one of the points; a centroid does not have to be a data point. | Part 1 |
| 7 | A | Step 4: "Repeat Step 2 and 3 until none of the cluster assignments change." No change means convergence. | C: the SSE does not have to reach zero. D would throw away a finished result. | Part 1 |
| 8 | C | Cluster 1: (1 − 3)² + 0² + (5 − 3)² = 8. Cluster 2: (10 − 11)² + (12 − 11)² = 2. SSE = 8 + 2 = 10. | A (6) adds the distances without squaring them. B (8) forgets cluster 2. | Part 2 |
| 9 | D | The SSE falls by 380, then by 270, then only by 15 and 10. The bend (the "elbow") is at K = 4. | B: K = 6 has the lowest SSE, but "the error decreases as k gets larger" every time, so the lowest SSE is not the rule. | Part 2 |
| 10 | B | K-means is unsupervised. It uses no labels at all, so this is not a limitation of it. | A, C and D are exactly the three limitations on slide 28. The question asks for the one that is NOT there. | Part 2 |
| 11 | A | Support count σ = "frequency of occurrence of an itemset". It is a whole number. | B: support is the "fraction of transactions that contain an itemset" (σ divided by the number of transactions). | Words you need; Part 3 |
| 12 | C | Support = 10/40 = 0.25. | A (10) is the support count, not the support. | Part 3 |
| 13 | B | Confidence = count(both) ÷ count(left side) = 30/50 = 0.60. | A (0.15 = 30/200) is the support of the rule. C (0.25 = 50/200) is the support of the left side alone. D is upside down; a confidence is never above 1. | Part 3 |
| 14 | D | Both rules come from the itemset {tea, cake}: "identical support but can have different confidence". The denominator of confidence is the left-hand side. | A: the confidences are equal only if tea and cake appear in the same number of transactions. | Parts 3–4 |
| 15 | A | Step 1 "Frequent Itemset Generation"; step 2 "Rule Generation". | B swaps the order. D is k-means, not association mining. | Part 4 |
| 16 | C | 2^5 = 32. | D (180) is the number of possible rules for d = 5: 3^5 − 2^6 + 1. B is d². | Part 4 |
| 17 | B | 0.30 × 50 = 15 transactions. | A (30) reads the percentage as a count. | Exam model answer; Part 5 |
| 18 | D | "Use efficient data structures to store the candidates or transactions. No need to match every candidate against every transaction." | A: a hash tree does not remove candidates. Pruning with the Apriori principle does that. | Parts 4 and 6 |
| 19 | C | {lemon, milk, sugar} is a superset of an infrequent itemset, so it "cannot be frequent". | A, B and D are not supersets of {lemon, milk}. Subsets of an infrequent itemset can still be frequent. | Part 5 |
| 20 | A | Slide wording: "This is known as the anti-monotone property of support." | B: the Apriori principle is the pruning rule ("if an itemset is frequent, then all of its subsets must also be frequent"). It holds because of this property. | Part 5; Easy to mix up |
| 21 | B | Join (same first item): PQ + PR → PQR; PQ + PS → PQS; PR + PS → PRS. Prune PQS (QS is not frequent) and PRS (RS is not frequent). PQR stays: PQ, PR and QR are all in L2. | A and C are made by the join but are then pruned. D is never made: QR has no partner with the same first item. | Part 5 |
| 22 | D | 2^5 − 2 = 30. | C (32) forgets to take away the two rules with an empty side (L → ∅ and ∅ → L). | Part 7 |
| 23 | A | Same itemset: c(WXY → Z) ≥ c(WX → YZ). Moving an item to the right-hand side can only lower the confidence, so WX → YZ fails too. | B, C and D have a different three-item left-hand side. Their confidence can be higher or lower, so it must be calculated. | Part 7 |
| 24 | C | Slide wording: "sell more diverse items (long tail)". | B: serendipity is an evaluation metric. D: information overload is the problem that recommenders reduce. | Part 8 |
| 25 | B | CF = "Tell me what's popular among my peers". It uses community data. | A: CB = "Show me more of the same what I've liked". C: KB = "Tell me what fits based on my needs". | Part 8 |
| 26 | D | KB "uses explicit knowledge about users and items … often based on rules or constraints", starting from user-specified requirements. | B: content-based learns from items the user liked before. Here the visitor states needs; no past likes are used. | Part 8 |
| 27 | A | CB uses the user profile plus product features (genre, actors): "more of the same". | B needs other users' ratings (community data). The site uses none. | Part 8 |
| 28 | C | Table: CB — "Feature matters. Over-specialize. Eliciting user feedback." | B belongs to CF. A belongs to KB. D gives KB the weakness of CB. | Part 8 |
| 29 | B | Two ratings are too few to trust. The slide example is "average 5 from 3 ratings" against "average 4.9 from 100 ratings". | A: cold start is about users or items with no ratings in CF. D: nothing is being explored here. | Part 8 |
| 30 | A | "too much exploitation: we may omit some very good items". | B is the risk of too much exploration. | Part 8 |
| 31 | D | Slide 87: kNN "is also called the memory-based approach". | A and B are model-based: a model is learned offline first. | Part 9 |
| 32 | C | 3 + [0.6 × (5 − 4) + 0.4 × (2 − 3)] / (0.6 + 0.4) = 3 + 0.2/1.0 = 3.20. | A (3.80) is the weighted average of the raw ratings, 0.6 × 5 + 0.4 × 2. It forgets to subtract each neighbour's average and to start from the active user's average. | Part 9 |
| 33 | A | Pearson sums over the items rated by both users. Adjusted cosine sums over the users who rated both items. Both use r̄u, a user's average. | B is the classic error: adjusted cosine subtracts the USER's average, not the item's. D: the slide example gives −1. | Part 10 |
| 34 | B | Adjusted value = rating − the user's average = 2 − 4 = −2. | A (−1) subtracts the item's average (2 − 3). | Part 10 |
| 35 | D | (0.8 × 5 + 0.2 × 2) / (0.8 + 0.2) = 4.4/1.0 = 4.40. | A (3.50) is the plain average of 5 and 2. It ignores the similarity weights. | Part 10 |
| 36 | C | Slide 106 wording. Stable similarities can be computed offline and reused for a long time. | A swaps items and users. B: "Item-based filtering does not solve the scalability problem itself". | Part 10 |
| 37 | A | This is the main problem of implicit ratings. The slide example: the user "might have bought a book for someone else". | B is the main problem of explicit ratings. D is false: implicit ratings "do not require additional efforts". | Part 11 |
| 38 | D | Slide wording: "Ask/force users to rate a set of items". | A: a bigger neighbourhood cannot help a user with no ratings, because no similarity can be computed. B only changes the weights of neighbours. | Part 11 |
| 39 | B | The Hidden 2 node (Oscar winners) is activated, so the system recommends LOTR 3. | A and D: the first hidden unit reacts to Sci-Fi/Fantasy films, and it is not the one activated. C: the slide names LOTR 3, not Glitter. | Part 11 |
| 40 | C | Serendipity = "both unexpected and pleasantly surprising". | A: novelty only needs an item "the user was not already aware of". It does not need the pleasant surprise. | Part 11 |

---

## Section B — True or False (25 questions, 1 mark each)

**1.** K is a parameter of the k-means algorithm that specifies the desired number of clusters.

**2.** In k-means, the new cluster centre is the median of the points assigned to the cluster.

**3.** In the assignment step, comparing squared distances gives the same nearest centroid as comparing Euclidean distances.

**4.** The elbow method chooses the value of K that has the lowest SSE.

**5.** Anomaly detection and news article clustering are both listed on the slides as applications of k-means.

**6.** The support of the rule X → Y is the fraction of transactions that contain both X and Y.

**7.** The confidence of X → Y is the number of transactions that contain both X and Y, divided by the number of transactions that contain Y.

**8.** With d = 6 unique items there are 602 possible association rules.

**9.** Once the two-step approach is used, frequent itemset generation is no longer computationally expensive.

**10.** If an itemset is infrequent, then all of its subsets must also be infrequent.

**11.** In the Apriori algorithm, Ck is the set of frequent k-itemsets and Lk is the set of candidate k-itemsets.

**12.** In the slide example with six items and a minimum support count of 3, support-based pruning reduces the number of candidate itemsets from 41 to 13.

**13.** In the hash-tree example, the transaction {1, 2, 3, 5, 6} is matched against only 9 of the 15 candidate itemsets.

**14.** In general, confidence has the same anti-monotone property as support.

**15.** Apriori is inefficient for dense data because the number of candidates grows exponentially.

**16.** Recommender systems reduce information overload by estimating relevance.

**17.** A content-based recommender needs community data, that is, the ratings of other users.

**18.** User-based collaborative filtering assumes that user preferences change quickly over time.

**19.** Pearson correlation takes differences in rating behaviour into account.

**20.** An analysis of the MovieLens data set suggests that a neighbourhood of 2 to 5 neighbours is reasonable in most real-world situations.

**21.** On the slides, user-based CF is called "memory-based", and item-based CF is given as an example of model-based approaches.

**22.** Default voting assigns default values to items that only one of the two users being compared has rated.

**23.** A Restricted Boltzmann Machine has three layers: an input layer, a hidden layer and an output layer.

**24.** MAE and RMSE are measures of rank accuracy.

**25.** Over-personalization can create "filter bubbles" that limit a user's exposure to diverse content.

### Answers — Section B

| Q | T/F | Reason (for a false statement: the corrected statement) |
|---|---|---|
| 1 | T | Slide 4: "The K is a parameter of the algorithm which specifies the desired number of clusters/groups". You choose it before the run. |
| 2 | F | Corrected: the new centre is the **average** (mean) of the assigned points — "Find new cluster center by taking the average of the assigned points". |
| 3 | T | The square root does not change which number is smaller. The slides also compare d² values. It saves work in the exam. |
| 4 | F | Corrected: the elbow method chooses "the k at which the SSE decreases abruptly" (the bend). The lowest SSE always belongs to the largest K. |
| 5 | T | Slide 23 lists image classification, image segmentation, clustering gene segmentation data, news article clustering, species clustering and anomaly detection. |
| 6 | T | Slide 33: support (s) = "fraction of transactions that contain both X and Y". |
| 7 | F | Corrected: divide by the number of transactions that contain **X**, the left-hand side. Confidence "measures how often items in Y appear in transactions that contain X". |
| 8 | T | R = 3^6 − 2^7 + 1 = 729 − 128 + 1 = 602. The slide prints "If d=6, R = 602 rules". |
| 9 | F | Corrected: "Frequent itemset generation is **still** computationally expensive". That is why the Apriori principle is needed to prune candidates. |
| 10 | F | Corrected: if an itemset is infrequent, all of its **supersets** are infrequent. Its subsets can still be frequent (subsets have equal or higher support). |
| 11 | F | Swapped. Corrected: **Ck** = candidate k-itemsets (before counting); **Lk** = frequent k-itemsets (after counting). |
| 12 | T | Without pruning: 6C1 + 6C2 + 6C3 = 6 + 15 + 20 = 41. With pruning: 6 + 6 + 1 = 13. |
| 13 | T | Slide 57: "Match transaction against 9 out of 15 candidates". The hash tree reduces the number of comparisons. |
| 14 | F | Corrected: "In general, confidence does NOT have an anti-monotone property". Only rules from the **same itemset** have it, with respect to the right-hand side. |
| 15 | T | Slide 62, disadvantage "Inefficient for Dense Data": many frequent itemsets, so "the number of candidates grows exponentially". |
| 16 | T | Slide wording (types of recommender systems): they "reduce information overload by estimating relevance". |
| 17 | F | Corrected: **collaborative filtering** needs community data. Content-based uses the user's own profile and the product features. |
| 18 | F | Corrected: it assumes that "user preferences remain **stable and consistent** over time" — similar taste in the past means similar taste in the future. |
| 19 | T | Slide 93. Pearson subtracts each user's mean, so a harsh rater and a generous rater can still be similar. |
| 20 | F | Corrected: "a neighborhood of **20 to 50** neighbors seems reasonable". |
| 21 | T | Slide 96: "User-based CF is said to be 'memory-based'" and "item-based CF is an example for model-based approaches" (item similarities can be computed offline). |
| 22 | T | Slide 109: "Default voting: assign default values to items that only one of the two users to be compared has rated". It is a fix for sparse data. |
| 23 | F | Corrected: an RBM is a "shallow, **two-layer**" neural net — the visible (input) layer and the hidden layer. |
| 24 | F | Corrected: MAE and RMSE measure **predict accuracy** (how well a rating is predicted). Rank accuracy uses precision and half-life utility. |
| 25 | T | Slide 135: "Risk of over-personalization and 'filter bubbles,' limiting user exposure to diverse content." |

---

## Section C — Short questions (15 questions, 2–6 marks each)

**C1 (3 marks).** Define clustering. Then name the two most popularly used clustering techniques and the type that the slides attach to each.

**C2 (5 marks).** A tutoring centre records two numbers for six students: (hours of self-study per week, number of mock papers done). The students are A(1, 3), B(2, 2), C(3, 4), D(7, 8), E(8, 6) and F(9, 7). The centre runs k-means with K = 2. The initial centroids are c1 = B(2, 2) and c2 = C(3, 4).

(a) Do the assignment step of iteration 1. Show the distances. (3 marks)

(b) Calculate the two new centroids. (2 marks)

**C3 (4 marks).** A cinema records the number of visits last month of five members: 2, 3, 4, 9 and 11. With K = 2, k-means ends with the clusters {2, 3, 4} and {9, 11}.

(a) Calculate the two centroids and the SSE. (3 marks)

(b) With K = 1 the SSE of the same data is 62.80. Explain in one sentence why the SSE is smaller with K = 2. (1 mark)

**C4 (4 marks).** A telecom company wants to cluster its customers with k-means. For each situation below, identify the limitation of k-means that applies (3 marks). Then explain, using the update step of the algorithm, why situation (iii) is a problem (1 mark).

- (i) The manager does not know how many customer groups exist in the data.
- (ii) On a scatter plot, one group of customers forms a ring around another group, and one group is much larger and denser than the other.
- (iii) One corporate account spends 100 times more than any other customer.

**C5 (3 marks).** Define (a) an association rule, (b) the support of a rule and (c) the confidence of a rule.

**C6 (5 marks).** A stationery shop near a school has these six transactions:

| TID | Items |
|---|---|
| 1 | Pen, Notebook |
| 2 | Pen, Notebook, Eraser |
| 3 | Pen, Ruler |
| 4 | Notebook, Eraser |
| 5 | Pen, Notebook, Ruler |
| 6 | Pen, Eraser |

(a) Calculate the support of {Pen, Notebook}. (1 mark)

(b) Calculate the confidence of Pen → Notebook and of Notebook → Pen. (2 marks)

(c) The shop uses minsup = 50% and minconf = 70%. Which of the two rules is kept? Explain why the two rules give different results. (2 marks)

**C7 (4 marks).** A snack kiosk sells d = 4 different items.

(a) How many possible itemsets are there? (1 mark)

(b) How many possible association rules are there? Use R = 3^d − 2^(d+1) + 1. (1 mark)

(c) The itemset that contains all four items is frequent. How many candidate rules can be generated from this one itemset? (1 mark)

(d) What do these numbers tell you about the brute-force approach? (1 mark)

**C8 (4 marks).** In an Apriori run, the frequent 2-itemsets are L2 = {BC, BD, BE, CD, DE}. The items are kept in alphabetical order.

(a) State the self-join rule. (1 mark)

(b) Generate the candidate 3-itemsets with the join step. (1 mark)

(c) Apply the prune step. Give C3 and the reason for each decision. (2 marks)

**C9 (2 marks).** A supermarket finds the rule {umbrella} → {instant noodles} with a high confidence. The manager says: "So buying an umbrella makes people buy noodles." Explain why this conclusion is wrong.

**C10 (6 marks).** For each business below, identify the type of recommender system (1 mark each) and state one shortcoming of that type from the slides (1 mark each).

- (i) A job website recommends to a user the jobs that users with a similar rating history liked.
- (ii) An online news site recommends articles whose topic and keywords match the articles that the reader has read before.
- (iii) An insurance website asks for the customer's age, budget and the cover needed. It then applies rules written by product experts to list suitable plans.

**C11 (4 marks).** A new restaurant app has no personalised recommender. It shows every user the same list, "most popular", ranked by average rating.

(a) State two problems of ranking items by their average rating. (2 marks)

(b) The app always shows only the current top items. Name this strategy and the opposite strategy, and state the risk of too much of each. (2 marks)

**C12 (5 marks).** A music app has these ratings (scale 1–5). "—" means not rated.

| | Song 1 | Song 2 | Song 3 | Song 4 | Song 5 |
|---|---|---|---|---|---|
| Kelvin | 4 | 2 | 5 | 1 | — |
| Mei | 3 | 3 | 5 | 1 | 4 |

Calculate the Pearson similarity between Kelvin and Mei. Show your working and say what the result means.

**C13 (5 marks).** A film site has these ratings (scale 1–5). Each user has rated only these three films.

| User | Film P | Film Q | Film R |
|---|---|---|---|
| Chan | 5 | 4 | 3 |
| Lee | 1 | 2 | 3 |
| Wong | 5 | 5 | 2 |
| Ho | 1 | 1 | 4 |

Calculate the adjusted cosine similarity between Film P and Film Q. Show your working and say what the result means.

**C14 (4 marks).** Describe the structure of a Restricted Boltzmann Machine (RBM), and explain how the slides use an RBM to recommend a movie.

**C15 (5 marks).** The product manager of a video app says: "Our MAE is low, so our recommender is good. And no user has complained about privacy."

(a) State what MAE measures. Then name and explain two other evaluation metrics from the slides that the manager should also check. (3 marks)

(b) State two privacy or trust issues from the slides that the app should check. (2 marks)

### Answers — Section C

**C1.**
1. Clustering is "an unsupervised learning problem". Its key objective is "to identify distinct groups (called clusters) based on some notion of similarity within a given dataset". (1)
2. K-means — the slides label it "divisive". (1)
3. Hierarchical clustering — the slides label it "agglomerative". (1)

*Plain words:* no labels are given. The method finds the groups by itself. *(Note: Part 1.)*

**C2.**

(a)
1. Method: calculate the Euclidean distance from every student to both centroids, and assign each student to the nearest centroid. Squared distances are enough for the comparison. (1)
2. Squared distances: (1)

| Student | to c1 (2, 2) | to c2 (3, 4) | Cluster |
|---|---|---|---|
| A(1, 3) | 1 + 1 = 2 | 4 + 1 = 5 | 1 |
| B(2, 2) | 0 | 1 + 4 = 5 | 1 |
| C(3, 4) | 1 + 4 = 5 | 0 | 2 |
| D(7, 8) | 25 + 36 = 61 | 16 + 16 = 32 | 2 |
| E(8, 6) | 36 + 16 = 52 | 25 + 4 = 29 | 2 |
| F(9, 7) | 49 + 25 = 74 | 36 + 9 = 45 | 2 |

3. Result: cluster 1 = {A, B}; cluster 2 = {C, D, E, F}. (1)

(b)
4. c1 = mean of {A, B} = ((1 + 2)/2, (3 + 2)/2) = **(1.5, 2.5)**. (1)
5. c2 = mean of {C, D, E, F} = ((3 + 7 + 8 + 9)/4, (4 + 8 + 6 + 7)/4) = (27/4, 25/4) = **(6.75, 6.25)**. (1)

*What happens next (not asked, but know it):* the run is not finished. In iteration 2, C(3, 4) has squared distance 4.5 to c1 and 19.13 to c2, so C moves to cluster 1. The centroids become (2, 3) and (8, 7). Iteration 3 changes nothing, so the algorithm has converged with {A, B, C} and {D, E, F}. *(Note: Part 1.)*

**C3.**

(a)
1. Centroids: (2 + 3 + 4)/3 = **3** and (9 + 11)/2 = **10**. (1)
2. Squared distances: cluster 1 → (2 − 3)² + (3 − 3)² + (4 − 3)² = 1 + 0 + 1 = 2; cluster 2 → (9 − 10)² + (11 − 10)² = 1 + 1 = 2. (1)
3. SSE = 2 + 2 = **4**. (1)

(b)
4. "When the number of clusters increases, they should be smaller, so distortion is also smaller": with two centroids, every point is closer to its own centroid than to the single overall mean (5.8). (1)

*Plain words:* SSE = "the sum of the squared distance between each member of the cluster and its centroid". Square first, then add. *(Note: Part 2.)*

**C4.**
1. (i) K-means "needs the number of clusters to be specified". The manager must choose K before the run. The elbow method can help, but "it also depends on nature of the application itself". (1)
2. (ii) K-means "has problems if the 'true' clusters are of differing sizes, densities, and non-globular shapes". A ring is a non-globular shape, and the two groups differ in size and density. (1)
3. (iii) "Presence of outlier can skew the results." (1)
4. In the update step the new centre is "the average of the assigned points". An average is pulled by one extreme value, so the centroid moves towards the outlier and away from the normal customers. (1)

*(Note: Part 2.)*

**C5.**
1. Association rule: "an implication expression of the form X → Y, where X and Y are itemsets". (1)
2. Support (s): the "fraction of transactions that contain both X and Y" = count(X and Y) ÷ total number of transactions. (1)
3. Confidence (c): it "measures how often items in Y appear in transactions that contain X" = count(X and Y) ÷ count(X). (1)

*Memory hook:* support = "both over all"; confidence = "both over left". *(Note: Part 3.)*

**C6.**

(a)
1. {Pen, Notebook} is in TID 1, 2 and 5, so the count is 3. Support = 3/6 = **0.50**. (1)

(b)
2. Pen is in 5 transactions. Confidence(Pen → Notebook) = 3/5 = **0.60**. (1)
3. Notebook is in 4 transactions. Confidence(Notebook → Pen) = 3/4 = **0.75**. (1)

(c)
4. Both rules have support 0.50, which meets minsup. Only **Notebook → Pen** (0.75) meets minconf = 0.70. Pen → Notebook (0.60) is dropped. (1)
5. The two rules come from the same itemset, so they have "identical support but can have different confidence". The denominator of confidence is the count of the left-hand side: 5 for Pen, 4 for Notebook. (1)

*(Note: Parts 3–4.)*

**C7.**
1. (a) 2^4 = **16** possible itemsets. (1)
2. (b) R = 3^4 − 2^5 + 1 = 81 − 32 + 1 = **50** possible rules. (1)
3. (c) 2^4 − 2 = **14** candidate rules (every way to split the itemset into a left side and a right side, without the two empty-side cases). (1)
4. (d) The numbers grow exponentially with d (six items already give 602 rules). Listing every rule and computing its support and confidence is "computationally prohibitive", so we need the two-step approach and pruning. (1)

*(Note: Parts 4 and 7.)*

**C8.**
1. (a) Two frequent k-itemsets are joined when their first k − 1 items are the same. For 2-itemsets this means the same first item. (1)
2. (b) BC + BD → BCD; BC + BE → BCE; BD + BE → BDE. CD and DE have no partner with the same first item, so nothing else is made. (1)
3. (c) BCE is pruned, because its subset CE is not in L2 (CE is not frequent). (1)
4. BCD is kept (BC, BD and CD are all frequent) and BDE is kept (BD, BE and DE are all frequent). So **C3 = {BCD, BDE}**. These two candidates must still be counted in the next scan of the database. (1)

*Plain words:* join makes the candidates; prune checks every k-item subset of each candidate against Lk. *(Note: Part 5.)*

**C9.**
1. "Implication means co-occurrence, not causality!" (1)
2. The rule only says that baskets with an umbrella often also contain noodles (confidence = how often Y appears in transactions that contain X). It predicts that the items occur together. It does not prove that one purchase causes the other. (1)

*(Note: Part 3.)*

**C10.**
1. (i) Collaborative filtering — it matches "like-minded" people and uses the ratings of the community. (1)
2. Shortcoming of CF (any one): "sparsity of ratings"; "cold start"; "other users' feedback matters" (it requires a user community). (1)
3. (ii) Content-based — it compares item information (text documents) with the user's own profile: "more of the same". (1)
4. Shortcoming of CB (any one): "over-specialize" (the reader only gets more of the same kind); "feature matters"; "eliciting user feedback". (1)
5. (iii) Knowledge-based — it uses "explicit knowledge about users and items", "often based on rules or constraints", from user-specified requirements. (1)
6. Shortcoming of KB (any one): "requires explicit knowledge engineering"; "hard to scale and maintain". (1)

*(Note: Part 8, the CF vs CB vs KB table.)*

**C11.**

(a)
1. "Uncertainty and size of data": an average from very few ratings is not reliable (for example an average of 5 from 3 ratings against 4.9 from 100 ratings). (1)
2. Bias: "some users give systematically higher ratings", and ratings are not distributed uniformly. (1)

(b)
3. The strategy is "pure exploitation" — always recommend "top items". Too much of it: "we may omit some very good items" (an item may have a poorer rating "just due to noise"). (1)
4. The opposite is exploration — presenting other items to get more data. Too much of it: "we present poor items needlessly". (1)

*Extra point worth knowing:* the slides' fix for (a) is to combine the average with the uncertainty (for example the standard deviation), as TrueSkill does. *(Note: Part 8.)*

**C12.**
1. Use only the co-rated items: P = Song 1 to Song 4. Song 5 is left out, because Kelvin has not rated it. (1)
2. Means over the co-rated items: Kelvin (4 + 2 + 5 + 1)/4 = 3; Mei (3 + 3 + 5 + 1)/4 = 3. (1)
3. Deviations — Kelvin: +1, −1, +2, −2. Mei: 0, 0, +2, −2. Numerator = (1 × 0) + (−1 × 0) + (2 × 2) + (−2 × −2) = **8**. (1)
4. Denominator = √(1 + 1 + 4 + 4) × √(0 + 0 + 4 + 4) = √10 × √8 = 3.162 × 2.828 = **8.944**. (1)
5. sim(Kelvin, Mei) = 8/8.944 = **0.89**. This is close to +1, so the two users have very similar taste. Mei is a good neighbour for Kelvin. (1)

*Watch out:* Mei's mean over ALL her ratings is 16/5 = 3.2. That mean is used later, in the prediction formula. It is not used in the similarity. *(Note: Part 9.)*

**C13.**
1. Average of each USER over all of that user's ratings: Chan 12/3 = 4; Lee 6/3 = 2; Wong 12/3 = 4; Ho 6/3 = 2. (1)
2. Adjusted ratings (rating − user average). Film P: +1, −1, +1, −1. Film Q: 0, 0, +1, −1. (1)
3. Numerator = (1 × 0) + (−1 × 0) + (1 × 1) + (−1 × −1) = **2**. (1)
4. Denominator = √(1 + 1 + 1 + 1) × √(0 + 0 + 1 + 1) = 2 × 1.414 = **2.828**. (1)
5. sim(P, Q) = 2/2.828 = **0.71**. The two films are quite similar: a user who rates P above his or her own average tends to rate Q at or above that average too. (1)

*Common mistake:* subtracting each FILM's average (3 for P and 3 for Q) gives 0.95. That is not the slide formula. The slide says the method must "take average user ratings into account". *(Note: Part 10.)*

**C14.**
1. An RBM is a shallow, two-layer neural net: the visible (input) layer and the hidden layer. (1)
2. Nodes are connected across the two layers but not inside the same layer: "There is no intra-layer communication – this is the restriction". The slides call it a symmetrical bipartite graph. (1)
3. Training: each input is multiplied by a weight, a bias is added, and the result goes through the activation (sigmoid) function to the hidden layer. Then the hidden activations go backward through the same weights to make a reconstruction. The reconstruction error (input − reconstruction) is used to update the weights, again and again. (1)
4. Recommendation: the hidden units learn latent factors (in the example, Sci-Fi/Fantasy films and Oscar winners). A new user's liked films activate a hidden unit, and the rebuilt visible values show which unseen film to recommend (LOTR 3 for a user who likes Gladiator and Titanic). (1)

*(Note: Part 11.)*

**C15.**

(a)
1. MAE (like RMSE) measures predict accuracy: "the ability of a CF system to predict a user's rating for an item". It says nothing about the other qualities below. (1)
2. and 3. Any two of these, 1 mark each: (2)
   - Rank accuracy: "how well the system orders recommendations" (precision; half-life utility).
   - Novelty: recommending items "the user was not already aware of".
   - Serendipity: items "both unexpected and pleasantly surprising".
   - Coverage: the percentage of items for which the system can generate predictions.
   - Learning rate: how quickly the system becomes an effective predictor as data begin to arrive.
   - Confidence: the ability to evaluate the likely quality of its own predictions.
   - User satisfaction: from surveys, or from retention and use statistics.

(b)
4. and 5. Any two of these, 1 mark each: (2)
   - User profiling and inference: the system "may infer sensitive attributes (e.g., political views, health status)" from behaviour, "sometimes without explicit consent".
   - Over-personalization and "filter bubbles", which limit exposure to diverse content.
   - Third-party sharing: user data "shared with or sold to third parties without clear user consent".
   - Regulatory compliance: privacy regulations such as GDPR and CCPA.

*Plain words:* "no complaints" does not prove there is no privacy risk. Users often do not know what is inferred about them. *(Note: Part 11.)*

---

## Section D — Long questions (4 questions, 8–15 marks each)

**D1 (12 marks).** MoveWell is a Hong Kong gym chain. For every member it stores two numbers: (group classes booked per month, personal-training sessions per month). No member has a label such as "heavy user". The manager wants to find groups of similar members so that each group can get its own offer.

(a) Is this a supervised or an unsupervised problem? State the key objective of k-means and one property of the clusters that it produces. (3 marks)

(b) Five members are M1(1, 1), M2(2, 2), M3(3, 1), M4(7, 6) and M5(8, 8). Run k-means with K = 2 and the initial centroids c1 = M1 and c2 = M2 until it converges. Show every assignment step and every update step. (6 marks)

(c) On the full membership data the analyst gets these SSE values: K = 1 → 5,200; K = 2 → 2,900; K = 3 → 1,100; K = 4 → 980; K = 5 → 900. Which K should MoveWell choose? Explain. The manager prefers K = 5 "because its SSE is the lowest". Is the manager right? (3 marks)

**D2 (15 marks).** HealthPlus is a small pharmacy chain. Its analyst takes six transactions from one morning:

| TID | Items |
|---|---|
| T1 | Mask, Sanitiser, Tissue |
| T2 | Mask, Sanitiser, Vitamin |
| T3 | Mask, Tissue |
| T4 | Sanitiser, Vitamin, Shampoo |
| T5 | Mask, Sanitiser, Tissue, Vitamin |
| T6 | Mask, Sanitiser |

Minimum support = 50%. Minimum confidence = 75%.

(a) Trace the Apriori algorithm to find all frequent itemsets. Show C1, L1, C2, L2 and C3. (7 marks)

(b) Generate all the association rules from your frequent itemsets that have two or more items. Give the support and the confidence of every rule, and state which rules meet the thresholds. (4 marks)

(c) Give two business suggestions for HealthPlus that are based on your rules. (2 marks)

(d) The real HealthPlus data has 20,000 products, and management wants a very low minimum support. State one advantage of the Apriori algorithm, and one disadvantage that will matter in this situation. (2 marks)

**D3 (14 marks).** ReadMore HK launched an online bookstore app two weeks ago. It sells 2,000 books. For each book it stores the title, the author, the genre and a short description. So far 500 users have registered, and most of them have rated no book or only one book. The owner wants to use collaborative filtering from the first day, "because Amazon uses it".

(a) State two benefits of a recommender system for ReadMore (the provider) and one benefit for its users. (3 marks)

(b) Explain why pure collaborative filtering will work badly for ReadMore at this moment. (3 marks)

(c) Recommend what ReadMore should do in this initial phase. Give three measures from the slides. (3 marks)

(d) ReadMore can collect star ratings, or it can use behaviour data. Give one example of implicit rating data for this app, one advantage of implicit ratings and one problem of implicit ratings. (3 marks)

(e) State two privacy issues that ReadMore must manage when it builds profiles of its readers. (2 marks)

**D4 (13 marks).** StarReel is a film streaming site. Four users have given these ratings (scale 1–5). Tina has not seen film F5.

| | F1 | F2 | F3 | F4 | F5 |
|---|---|---|---|---|---|
| Tina | 4 | 2 | 5 | 3 | ? |
| Leo | 5 | 2 | 4 | 3 | 4 |
| Mandy | 3 | 1 | 5 | 2 | 5 |
| Sam | 2 | 5 | 1 | 4 | 2 |

The Pearson similarities with Tina (calculated over F1–F4) are: Leo 0.80, Mandy 0.98, Sam −0.99.

(a) State the basic assumption of user-based collaborative filtering and the only input that it needs. (2 marks)

(b) Which two users should be Tina's neighbours? Explain what Sam's similarity value means. (2 marks)

(c) Predict Tina's rating for F5 with the prediction formula from the slides. Show your working. Should StarReel recommend F5 to Tina? (5 marks)

(d) StarReel grows to 3 million users, and the user-based method becomes too slow. Explain the item-based alternative and why it helps. (4 marks)

### Answers — Section D

**D1.** Mark split: (a) 3 = one mark per point; (b) 6 = 2 for the first assignment table, 1 for each later step; (c) 3 = choice, reason, answer to the manager.

(a)
1. It is an **unsupervised** learning problem: there are no labels, and the task is to "identify distinct groups (called clusters) based on some notion of similarity". (1)
2. Objective of k-means: to "organize data into clusters such that there is high intra-cluster similarity and low inter-cluster similarity". (1)
3. Property (any one): "an item will only belong to one cluster, not several"; the result is "a specific number of disjoint, non-hierarchical clusters"; the number is set by the parameter K. (1)

(b) Squared Euclidean distances are used for the comparison.

4. **Iteration 1 — assign.** (2)

| Member | to c1 (1, 1) | to c2 (2, 2) | Cluster |
|---|---|---|---|
| M1(1, 1) | 0 | 1 + 1 = 2 | 1 |
| M2(2, 2) | 1 + 1 = 2 | 0 | 2 |
| M3(3, 1) | 4 + 0 = 4 | 1 + 1 = 2 | 2 |
| M4(7, 6) | 36 + 25 = 61 | 25 + 16 = 41 | 2 |
| M5(8, 8) | 49 + 49 = 98 | 36 + 36 = 72 | 2 |

5. **Update.** c1 = mean of {M1} = (1, 1). c2 = mean of {M2, M3, M4, M5} = ((2 + 3 + 7 + 8)/4, (2 + 1 + 6 + 8)/4) = **(5, 4.25)**. (1)

6. **Iteration 2 — assign.** M2 and M3 move to cluster 1. (1)

| Member | to c1 (1, 1) | to c2 (5, 4.25) | Cluster |
|---|---|---|---|
| M1(1, 1) | 0 | 16 + 10.56 = 26.56 | 1 |
| M2(2, 2) | 2 | 9 + 5.06 = 14.06 | 1 (moved) |
| M3(3, 1) | 4 | 4 + 10.56 = 14.56 | 1 (moved) |
| M4(7, 6) | 61 | 4 + 3.06 = 7.06 | 2 |
| M5(8, 8) | 98 | 9 + 14.06 = 23.06 | 2 |

7. **Update.** c1 = mean of {M1, M2, M3} = ((1 + 2 + 3)/3, (1 + 2 + 1)/3) = **(2, 1.33)**. c2 = mean of {M4, M5} = ((7 + 8)/2, (6 + 8)/2) = **(7.5, 7)**. (1)

8. **Iteration 3 — assign.** M1: 1.11 against 78.25. M2: 0.44 against 55.25. M3: 1.11 against 56.25. M4: 46.78 against 1.25. M5: 80.44 against 1.25. No member changes cluster, so the algorithm has **converged**. Final clusters: {M1, M2, M3} (light users) and {M4, M5} (heavy users). (1)

(c)
9. Choose **K = 3**. (1)
10. The SSE falls by 2,300 (K = 1 to 2) and by 1,800 (K = 2 to 3), but then only by 120 and 80. The bend, or "elbow", is at K = 3: "choose the k at which the SSE decreases abruptly". (1)
11. The manager is not right. "The error decreases as k gets larger" every time, because more clusters are smaller, "so distortion is also smaller". So the lowest SSE only means the largest K, and the gain from K = 3 to K = 5 is small (200 out of 5,200). The final choice "also depends on nature of the application itself". (1)

*(Note: Parts 1 and 2.)*

**D2.** Mark split: (a) 7 = one mark per step; (b) 4 = rules listed 1, supports 1, confidences 1, conclusion 1; (c) 2 = one mark per suggestion; (d) 2 = advantage 1, disadvantage 1.

(a)
1. Minimum support count = 0.50 × 6 = **3** transactions. (1)
2. **C1** (first scan): Mask 5, Sanitiser 5, Shampoo 1, Tissue 3, Vitamin 3. (1)
3. **L1**: {Mask} 5, {Sanitiser} 5, {Tissue} 3, {Vitamin} 3. Shampoo (1 < 3) is dropped. (1)
4. **C2** (join L1 with itself): {Mask, Sanitiser}, {Mask, Tissue}, {Mask, Vitamin}, {Sanitiser, Tissue}, {Sanitiser, Vitamin}, {Tissue, Vitamin}. No pair with Shampoo is made: by the Apriori principle, an itemset with an infrequent subset cannot be frequent. (1)
5. Second scan: (1)

| Candidate | Transactions | Count | Frequent? |
|---|---|---|---|
| {Mask, Sanitiser} | T1, T2, T5, T6 | 4 | Yes |
| {Mask, Tissue} | T1, T3, T5 | 3 | Yes |
| {Mask, Vitamin} | T2, T5 | 2 | No |
| {Sanitiser, Tissue} | T1, T5 | 2 | No |
| {Sanitiser, Vitamin} | T2, T4, T5 | 3 | Yes |
| {Tissue, Vitamin} | T5 | 1 | No |

6. **L2**: {Mask, Sanitiser} 4, {Mask, Tissue} 3, {Sanitiser, Vitamin} 3. (1)
7. **C3**: the join needs the same first item, so only {Mask, Sanitiser} + {Mask, Tissue} → {Mask, Sanitiser, Tissue}. It is **pruned**, because its subset {Sanitiser, Tissue} is not frequent. C3 is empty, so the algorithm stops. (1)

All frequent itemsets with support: {Mask} 5/6 = 0.83; {Sanitiser} 0.83; {Tissue} 0.50; {Vitamin} 0.50; {Mask, Sanitiser} 4/6 = 0.67; {Mask, Tissue} 0.50; {Sanitiser, Vitamin} 0.50.

(b)
8. Each frequent 2-itemset gives 2² − 2 = 2 rules, so there are six rules. (1)

| Rule | Support | Confidence | ≥ 75%? |
|---|---|---|---|
| Mask → Sanitiser | 4/6 = 0.67 | 4/5 = 0.80 | Yes |
| Sanitiser → Mask | 4/6 = 0.67 | 4/5 = 0.80 | Yes |
| Mask → Tissue | 3/6 = 0.50 | 3/5 = 0.60 | No |
| Tissue → Mask | 3/6 = 0.50 | 3/3 = 1.00 | Yes |
| Sanitiser → Vitamin | 3/6 = 0.50 | 3/5 = 0.60 | No |
| Vitamin → Sanitiser | 3/6 = 0.50 | 3/3 = 1.00 | Yes |

9. Supports correct: support = count of the whole itemset ÷ 6. (1)
10. Confidences correct: confidence = count of the whole itemset ÷ count of the left-hand side. (1)
11. Conclusion: all six rules meet minsup. Four rules also meet minconf: **Mask → Sanitiser, Sanitiser → Mask, Tissue → Mask, Vitamin → Sanitiser**. (1)

(c) Any two well-explained points, 1 mark each: (2)

12. Cross-sell with the 100% rules: when a customer buys tissue, suggest masks; when a customer buys vitamins, suggest sanitiser.
13. Bundle or place together masks and sanitiser: the rule holds at 80% in both directions and covers 67% of all baskets.
14. Mind the direction: do not push tissue to every mask buyer (only 60%), and do not push vitamins to every sanitiser buyer (only 60%).
15. Use the rules with care: "implication means co-occurrence, not causality", and six transactions are a very small sample, so check the rules on more data.

(d)
16. Advantage (any one): it is "simple and easy to understand" and to implement; or it "uses the Apriori principle for pruning", which "prunes the search space and avoids unnecessary computations". (1)
17. Disadvantage: "high computational cost" — it "generates a large number of candidate itemsets, especially for datasets with many items or low minimum support thresholds". HealthPlus has both: many items and a low minsup. (It is also "inefficient for dense data".) (1)

*(Note: Parts 3, 5 and 7, and the model answer to the 2025-26 Q24.)*

**D3.** Mark split: one mark per point in every part.

(a)
1. and 2. Provider, any two: "sell more items"; "sell more diverse items (long tail)"; "increase user satisfaction, fidelity"; "better understand what users want". (2)
3. User, any one: "find some good items"; "understand what items are popular"; get a recommended sequence or bundle; "explore something new". (1)

*Evidence from the slides:* Amazon gets 35% of its sales from recommendations, and Netflix 2/3 of the movies watched.

(b)
4. CF is "information filtering by collecting human judgments (ratings)". It "requires only matrix of ratings", but that means it "requires user community". ReadMore has almost no ratings yet. (1)
5. Sparsity: with so few ratings the matrix is very sparse. Two users rarely have rated the same books, so similarities cannot be computed well. Sparse rating matrices give "poor recommendation quality". (1)
6. Cold start: "How to recommend new items? What to recommend to new users?" A new book has no ratings and a new user has rated nothing, so no neighbours can be found. Almost every ReadMore user and book is "new". (1)

(c) Any three, 1 mark each: (3)

7. "Ask/force users to rate a set of items", for example at sign-up.
8. "Use another method … in the initial phase": a content-based recommender. ReadMore already has the item features it needs (title, author, genre, description), and this method needs no community data.
9. Or start with non-personalized recommendations ("most popular items") or demographic recommendations.
10. Use default voting: give default values to items that only one of the two compared users has rated.
11. Use a better algorithm for sparse data, for example recursive CF: if a very close neighbour has not rated the book, first predict that neighbour's rating and then use it.

*Later:* when enough ratings exist, ReadMore can add CF to the content-based part. That is a hybrid: "combinations of various inputs and/or composition of different mechanism". The slides list hybrid as a type, not as a cold-start fix, so do not count on a mark for it here.

(d)
12. Example (any one): a purchase read as a positive rating; clicks; page views; time spent on a book's page; demo downloads. (1)
13. Advantage: implicit ratings "can be collected constantly and do not require additional efforts from the side of the user". This helps directly against sparsity. (1)
14. Problem: "one cannot be sure whether the user behavior is correctly interpreted". The user may have bought the book for someone else, or may not like it after reading. (1)

(e) Any two, 1 mark each: (2)

15. User profiling and inference: reading behaviour may reveal sensitive attributes ("political views, health status"), "sometimes without explicit consent".
16. Over-personalization and "filter bubbles": readers see only one kind of book.
17. Third-party sharing: data "shared with or sold to third parties without clear user consent".
18. Regulatory compliance: privacy regulations (the slides name GDPR and CCPA) on data collection, storage and user rights.

*(Note: Parts 8 and 11.)*

**D4.** Mark split: (a) 2; (b) 2; (c) 5 = one mark per line of working; (d) 4 = one mark per point.

(a)
1. Assumption: "users with similar taste in past will have similar taste in future"; user preferences "remain stable and consistent over time". (1)
2. Input: it "requires only matrix of ratings" — the user–item rating matrix. No product features or knowledge rules are needed. (1)

(b)
3. Neighbours: **Leo (0.80) and Mandy (0.98)**. They have the highest positive similarity with Tina, and both have rated F5. (1)
4. Sam's value of −0.99 is close to −1 (Pearson lies between −1 and +1). His taste is almost exactly opposite to Tina's: what she rates high, he rates low. He is not a "peer", so he is left out. (1)

(c) Formula: pred(a, p) = r̄a + Σ sim(a, b) × (r(b, p) − r̄b) ÷ Σ sim(a, b).

5. Tina's average: (4 + 2 + 5 + 3)/4 = **3.5**. (1)
6. Each neighbour's average over ALL of that neighbour's ratings: Leo (5 + 2 + 4 + 3 + 4)/5 = **3.6**; Mandy (3 + 1 + 5 + 2 + 5)/5 = **3.2**. (1)
7. Weighted deviations: 0.80 × (4 − 3.6) + 0.98 × (5 − 3.2) = 0.32 + 1.764 = **2.084**. (1)
8. pred(Tina, F5) = 3.5 + 2.084/(0.80 + 0.98) = 3.5 + 2.084/1.78 = 3.5 + 1.17 = **4.67**. (1)
9. 4.67 is far above Tina's own average of 3.5 and near the top of the 1–5 scale. StarReel should recommend F5. (1)

*In plain words:* start from Tina's own average. Both neighbours rated F5 above their own averages, so Tina's prediction goes up. *Common mistake:* the plain average of the two neighbours' ratings, (4 + 5)/2 = 4.5, ignores the similarity weights and the different rating habits.

(d)
10. Idea: "use the similarity between items (and not users) to make predictions". To predict Tina's rating for F5, find the films most similar to F5 and use Tina's own ratings of those films. (1)
11. Similarity measure: cosine similarity "produces better results in item-to-item filtering". The adjusted cosine version takes "average user ratings into account" by subtracting each user's average. (1)
12. Pre-processing, as Amazon.com did in 2003: "calculate all pair-wise item similarities in advance". This works because "item similarities are supposed to be more stable than user similarities". (1)
13. Why it helps: at run time the neighbourhood is small, "because only items are taken into account which the user has rated", so a prediction is fast. The user-based method is memory-based: it uses the whole rating matrix directly and "does not scale for most real-world scenarios". (1)

*Also worth one sentence:* item-based filtering "does not solve the scalability problem itself"; it is the pre-computation that helps. In theory up to N² item similarities must be stored (N = number of items). *(Note: Parts 9 and 10.)*

---

## Section E — Understand it, do not just memorise it (6 questions)

**E1.** In the elbow method the SSE always falls when K rises. Why? What would the SSE be if K were equal to the number of data points, and why would that result be useless?

**E2.** Why can Apriori throw away the candidate {A, B, C} without counting it, once {A, B} is known to be infrequent? What would go wrong if support did not have the anti-monotone property?

**E3.** Why do the slides split association mining into "frequent itemsets first, rules second"? And why can a rule pass minconf in one direction but fail in the other? Use the numbers of D2.

**E4.** Pearson correlation and adjusted cosine similarity both subtract the user's average before they compare ratings. Why? What would go wrong without this step?

**E5.** Cold start hurts collaborative filtering badly. Why does it not hurt a content-based or a knowledge-based recommender in the same way? What do those two types pay instead, and how does a hybrid use this?

**E6.** Connect this lecture to other lectures of the course: (a) BI4 — how is clustering different from classification? (b) CRM3 — what does k-means give to market segmentation? (c) CRM2 and BI1 — what do association rules give to cross-selling?

### Answers — Section E

**E1.** With more clusters, each cluster is smaller, so every point is closer to its centroid: "distortion is also smaller". If every point had its own cluster, each point would be its own centroid, every distance would be 0 and the SSE would be 0. **(extra, not on the slides)** But a "cluster" of one customer tells the business nothing about groups of similar customers. So the goal is not the lowest SSE. The goal is the K where one more cluster stops giving a big drop — the elbow. Even then, the choice "also depends on nature of the application itself".

**E2.** Every transaction that contains {A, B, C} also contains {A, B}. So the count of ABC can never be larger than the count of AB: "support of an itemset never exceeds the support of its subsets". If AB is already below minsup, ABC must be below it too, and counting it would be wasted work. If support could rise when an item is added, an infrequent pair could hide a frequent triple. Pruning would then lose real frequent itemsets, and the only safe method would be the brute-force count of all 2^d itemsets, which is too expensive.

**E3.** All rules made from one itemset have the same support, the support of the whole itemset. So the support test is needed only once per itemset: "we may decouple the support and confidence requirements". Step 1 deals with support and can use Apriori pruning. Step 2 deals with confidence only, where confidence = σ(itemset) ÷ σ(left-hand side). The direction matters because the denominator is the count of the left side. In D2, Tissue → Mask = 3/3 = 1.00, but Mask → Tissue = 3/5 = 0.60, because Mask is also in two baskets without tissue.

**E4.** People use the rating scale differently: "some users give systematically higher ratings". Take a generous user who rates three items 5, 3, 4 and a harsh user who rates them 3, 1, 2. Their taste is the same; one is just two points lower. After each user's own average is subtracted, both become +1, −1, 0, and the Pearson similarity is 1.00. This is what "takes differences in rating behavior into account" means. Without the subtraction, a "3" from the generous user (below that user's average of 4) and a "3" from the harsh user (above that user's average of 2) would count as the same opinion, although they mean opposite things.

**E5.** CF compares people through the rating matrix, so a new user or a new item with no ratings has nothing to compare: CF "requires user community". A content-based system uses item features (title, genre, actors), and these exist from the day an item is listed. A knowledge-based system uses the user's stated requirements and rules, so it needs no ratings at all. The price: content-based tends to "over-specialize" and still has to elicit the user's own feedback; knowledge-based "requires explicit knowledge engineering" and is "hard to scale and maintain". A hybrid combines them, for example content-based in the initial phase and CF once enough ratings exist. That is exactly the slides' fix: "use another method (e.g., content-based, demographic or simply non-personalized) in the initial phase".

**E6.** (a) In BI4, classification and regression learn from labelled data (supervised learning). In BI5, clustering has no labels (unsupervised learning), so it must find the groups by itself; BI4 lists four types of data mining, and BI5 covers the last two, clustering and association. (b) CRM3 defines a market segment as "a group of customers who share a similar set of needs and wants". K-means on customer data (age, income, spending score — the mall example on slide 17) is a BI way to find such groups from data instead of guessing them. (c) CRM2 says "Cross-Selling. Bundle items by datamining techniques", and BI1 lists "Market-Basket Analysis" for bundle offers. Apriori is that technique: a rule such as Tissue → Mask tells the shop which items to offer together.

---

## The ten most likely questions from this bank

| Rank | Question (e.g. C4) | Why it is likely |
|---|---|---|
| 1 | D2 | The Apriori trace with rules and business suggestions was the 25-mark Q24 of the 2025-26 final. The same format with new data is the safest bet. |
| 2 | D1 | K-means has never been a long question. The note calls it a strong candidate. Hand-run iterations plus the elbow method fit a 10–15 mark question. |
| 3 | D4 | Collaborative filtering has never been a long question either. The prediction formula is short and easy to mark step by step. |
| 4 | C13 | The adjusted cosine formula was printed in the 2025-26 paper. A calculation with it is the natural next step. |
| 5 | C12 | Pearson similarity is the standard user-based calculation and pairs with the prediction formula. |
| 6 | C6 | Support and confidence of one rule in both directions is the core of every association question and fits 4–5 marks. |
| 7 | C10 | "Which method fits this business situation" is the examiner's favourite style. The CF vs CB vs KB table gives ready-made marks. |
| 8 | C8 | The join and prune steps are where marks are lost when an Apriori trace goes on to 3-itemsets. |
| 9 | D3 | Cold start, sparsity and explicit against implicit ratings are classic list answers, here wrapped in one business case. |
| 10 | C4 | The three limitations of k-means are a ready-made 3-mark list, and the outlier point links to the update step. |

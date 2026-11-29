# Question Bank — BI4 Data Mining and Their Applications (1): Regression, Classification, Decision Trees

> **Source:** lecture note 09 and the slides. **Contents:** 40 MCQ · 25 True/False · 15 short questions · 4 long questions · 6 understanding questions.
> **How to use:** cover the answers. Do one section, mark it, and reread the note part named in the answer for every lost mark.
> **Calculations:** every number in this file was checked with Python. The methods are the note's methods: `b1 = Sxy / Sxx`, `b0 = ȳ − b1·x̄`, sigmoid `1 / (1 + e^(−z))`, entropy with log base 2, `Gain = H(parent) − weighted entropy`. Final answers are given to 2 decimal places. All data sets are new.

---

## Section A — Multiple choice (40 questions, 1 mark each)

### A1. Data mining and the four techniques (slides 2–5)

**1.** "The process of discovering patterns, trends, and useful information from large sets of data using statistical, mathematical, and computational techniques" is the slide definition of:

A. Curve fitting  B. Data mining  C. Forecasting  D. Classification

**2.** An insurance company in Hong Kong has 20,000 past claims. Its experts have marked each claim "genuine" or "fake". The company wants a model that marks every new claim in the same way. Which data mining technique fits?

A. Classification  B. Regression  C. Clustering  D. Association analysis

**3.** A property agency wants to predict the selling price (in HK$) of a flat from its floor area. Which technique fits?

A. Classification  B. Clustering  C. Association analysis  D. Regression

**4.** A telecom company holds the usage records of 300,000 customers. Nobody has labelled the customers. The company wants to find groups of customers with similar usage. Which technique fits?

A. Classification  B. Regression  C. Clustering  D. Logistic regression

**5.** A convenience-store chain studies its receipts and finds the rule {instant noodles} → {soft drink} [2%, 60%]. Which technique produced this rule?

A. Classification  B. Association analysis  C. Clustering  D. Regression

**6.** A bank wants to predict whether a customer will "default" or "repay". It decides to use logistic regression. Which data mining task is the bank doing?

A. Regression  B. Clustering  C. Classification  D. Association analysis

**7.** Which statement is correct?

- A. Clustering uses predefined labels to form its groups.
- B. Regression predicts discrete labels such as yes/no.
- C. Classification is a method of unsupervised learning.
- D. Classification and regression both make predictions based on input features.

### A2. Regression: terms, least squares, steps, validation, curve fitting, forecasting (slides 6–34)

**8.** Which of the following is NOT a name for the variable x in y = F(x)?

A. Independent variable  B. Explanatory variable  C. Response variable  D. Predictor variable

**9.** A courier company wants to model how the loading time of a van depends on the number of parcels. The supervisor decides how many parcels go into each van. Which variable should be the independent variable x?

A. The loading time  B. The number of parcels  C. The residual  D. The intercept

**10.** For a data set, Sxy = 45 and Sxx = 18. The least-squares slope b1 is:

A. 2.50  B. 0.40  C. 27.00  D. 63.00

**11.** A least-squares line has slope b1 = 3. The means are x̄ = 5 and ȳ = 22. The intercept b0 is:

A. 37  B. 4.4  C. 7  D. −7

**12.** A shop fits the line y = 12 + 4x, where x is the number of promoters and y is the daily sales (HK$'000). On a day with 6 promoters the actual sales were 40. The residual for that day is:

A. 4  B. −4  C. 36  D. 76

**13.** An analyst has looked at the scatterplot and has estimated b0 and b1 by least squares. According to the slides' steps in a regression analysis, what comes next?

- A. Examine the scatterplot of the data.
- B. Validate the line by examining the residuals.
- C. Estimate the regression parameters.
- D. Calculate the information gain of x.

**14.** A junior analyst builds a regression model with 500 sales records. He measures its error on the same 500 records and reports that the model is "very accurate". According to the slides, what should he have done?

- A. Used all 500 records for testing only.
- B. Split the data into training data and test data.
- C. Fitted a polynomial curve instead of a line.
- D. Removed the intercept b0 from the model.

**15.** Which form is the exponential curve on the curve-fitting slides?

A. y = b0 + b1x  B. y = b0 + b1x + b2x²  C. y = b0·sin(b1x + b2x²)  D. y = b0·b1^x

**16.** A café records its revenue for months 1 to 6 and fits the line y = 50 + 8x (x = month number, y in HK$'000). The forecast for month 8 is:

A. 98  B. 106  C. 114  D. 122

### A3. Classification basics, overfitting and underfitting (slides 35–40)

**17.** A classifier has 58% accuracy on the training data and 56% accuracy on the test data. The most likely problem is:

A. Underfitting  B. Overfitting  C. Imbalanced classes  D. A tree that is too deep

**18.** A bank's training set has 99,800 normal transactions and 200 fraud transactions. Which problem named on the classification slides does this data set show?

A. Underfitting  B. Overfitting  C. Non-rectangular regions  D. Imbalanced classes

**19.** The slides say a classifier "can be evaluated by its accuracy". Which rates do the slides also call "vital"?

A. Support and confidence  B. False negative and false positive rates  C. Slope and intercept  D. Entropy and information gain

### A4. Logistic regression (slides 41–68)

**20.** "An S-shaped curve that can take any real-valued number and map it into a value between 0 and 1, but never exactly at those limits" describes:

A. The logistic (sigmoid) function  B. The least-squares line  C. The exponential curve y = b0·b1^x  D. The polynomial curve

**21.** A payment company wants to predict which ONE of three payment methods a customer prefers: Octopus, credit card or cash. The three methods have no order. Which type of logistic regression fits?

A. Binary  B. Ordinal  C. Multinomial  D. Linear

**22.** A logistic model for "customer buys the insurance plan" has b0 = −3 and b1 = 0.5, where x is the number of branch visits. For a customer with x = 10, P(buy) is about:

A. 0.12  B. 0.50  C. 0.73  D. 0.88

**23.** For one customer, a binary logistic model gives P(Y = 1 | X) = 0.35. Which line is correct?

- A. P(Y = 0 | X) = 0.65, and the model predicts class 0.
- B. P(Y = 0 | X) = 0.65, and the model predicts class 1.
- C. P(Y = 0 | X) = 0.35, and the model predicts class 0.
- D. P(Y = 0 | X) = 0.35, and the model predicts class 1.

**24.** A logistic model has b0 = −6 and b1 = 0.2, where x is the customer's age. With the usual cut-off of 0.5, from which age does the model start to predict class 1?

A. 6  B. 25  C. 30  D. 35

**25.** Which of the following is NOT listed on the slides as an advantage of logistic regression?

- A. It performs well when the dataset is linearly separable.
- B. It gives the size and the direction of each predictor's effect.
- C. It is easier to implement, interpret and very efficient to train.
- D. It can predict continuous values such as a price.

**26.** Which statement correctly distinguishes linear regression from logistic regression?

- A. Linear regression predicts a class, while logistic regression predicts a continuous value.
- B. Linear regression predicts a continuous value, while logistic regression predicts a class or binary outcome.
- C. Linear regression is supervised, while logistic regression is unsupervised.
- D. Linear regression belongs to the general linear model family, while logistic regression does not.

### A5. Decision trees and the ID3 algorithm (slides 69–86)

**27.** In a decision tree, a leaf node represents:

A. A test on an attribute  B. An outcome of a test  C. A class label (or class distribution)  D. A candidate threshold

**28.** ID3 is building a churn tree. At one node, the 7 remaining records are all "stay". What does the algorithm do at this node?

- A. It stops and makes a leaf labelled "stay".
- B. It splits on the attribute with the highest entropy.
- C. It raises the subtree onto another node.
- D. It splits on the attribute with the highest information gain.

**29.** On the slides, "finding the minimal decision tree consistent with the data" is described as:

A. NP-hard  B. Guaranteed by ID3  C. A least-squares problem  D. Unsupervised learning

**30.** Two trees classify the training data equally well. Tree X has 6 nodes and tree Y has 45 nodes. Which principle from the slides says "prefer tree X"?

A. The greedy heuristic  B. Occam's Razor  C. The method of least squares  D. Subtree raising

### A6. Entropy and information gain (slides 87–111)

**31.** "The expected reduction in entropy caused by partitioning on this attribute" is the slide definition of:

A. Self-information  B. Weighted average entropy  C. Entropy  D. Information gain

**32.** A node contains 3 "buy" records and 9 "not buy" records. Its entropy (log base 2) is:

A. 0.25  B. 0.50  C. 0.81  D. 1.00

**33.** A node contains 5 "gold", 5 "silver", 5 "bronze" and 5 "basic" customers. Its entropy is:

A. 1 bit  B. 2 bits  C. 3 bits  D. 4 bits

**34.** An attribute splits a node of 10 records into subset 1 (4 records, entropy 0) and subset 2 (6 records, entropy 1.0). The weighted average entropy after the split is:

A. 0.40  B. 0.50  C. 1.00  D. 0.60

**35.** A node has 5 "yes" and 5 "no". The attribute Member splits it into Member = yes (4 yes, 1 no) and Member = no (1 yes, 4 no). The entropy of a 4 : 1 node is 0.722. The information gain of Member is:

A. 0.28  B. 0.72  C. 1.00  D. 1.72

**36.** At the root of a tree the gains are: Gain(Age group) = 0.12, Gain(District) = 0.03, Gain(Gender) = 0.01 and Gain(Contract type) = 0.31. Which attribute does ID3 choose as the root?

A. Age group  B. District  C. Gender  D. Contract type

### A7. Continuous attributes, pruning, strengths and weaknesses (slides 112–124)

**37.** A bank sorts five customers by monthly card spending (HK$'000). The class is written under each value.

| Spending | 20 | 35 | 50 | 65 | 90 |
|---|---|---|---|---|---|
| Accepts offer | No | No | Yes | Yes | No |

Which value is a candidate threshold for the attribute Spending?

A. 27.5  B. 42.5  C. 57.5  D. 52.0

**38.** A team tells its tree-building program: "Never grow the tree deeper than 4 levels." This is an example of:

A. Pre-pruning  B. Post-pruning  C. Subtree replacement  D. Subtree raising

**39.** Which statement about pruning is correct?

- A. Pre-pruning waits until the full tree has been built.
- B. Subtree raising replaces an entire subtree by a single leaf node.
- C. In subtree replacement, the change is kept when the accuracy is not worse than before.
- D. Post-pruning fixes the depth of the tree before building starts.

**40.** Which of the following is NOT a weakness of decision trees on the slides?

- A. They are not suitable for prediction of continuous attributes.
- B. They are computationally expensive to train.
- C. They do not treat non-rectangular regions well.
- D. They cannot handle categorical independent variables.

### Answers — Section A

**Quick key:** 1 B · 2 A · 3 D · 4 C · 5 B · 6 C · 7 D · 8 C · 9 B · 10 A · 11 C · 12 A · 13 B · 14 B · 15 D · 16 C · 17 A · 18 D · 19 B · 20 A · 21 C · 22 D · 23 A · 24 C · 25 D · 26 B · 27 C · 28 A · 29 A · 30 B · 31 D · 32 C · 33 B · 34 D · 35 A · 36 D · 37 B · 38 A · 39 C · 40 D

| Q | Answer | Why it is right | Why the tempting wrong option is wrong | Note part |
|---|---|---|---|---|
| 1 | B | It is the slide definition of data mining, word for word. | D (classification) is only one of the four types of data mining. It is not the whole process. | Words you need; Part 1 |
| 2 | A | The outcome is a category ("genuine" / "fake") and the past claims carry labels. Classification "predicts discrete labels or categories". | C (clustering) also makes groups, but it "does not use predefined labels". Here the labels exist. | Part 1 |
| 3 | D | A price is a number. Regression "predicts continuous values (e.g., price, temperature)". | A (classification) would only give a category such as "cheap" or "expensive", not the price itself. | Part 1 |
| 4 | C | There are no labels, and the aim is to "group similar data points together into clusters". Clustering is "a method of unsupervised learning". | A (classification) and D (logistic regression, which is a classifier) both need labelled examples. There are none. | Part 1 |
| 5 | B | A rule "X → Y [support, confidence]" comes from association analysis: "what items are frequently purchased together". Here support = 2% and confidence = 60%. | C (clustering) groups similar customers. It does not give rules about items bought together. | Part 1 |
| 6 | C | The outcome is a category ("default" / "repay"). Logistic regression is "a classification approach": "though the name of algorithm carries regression, it is used for classification". | A (regression) is the trap in the name. Regression predicts a continuous value, not a class. | Part 4, What it is |
| 7 | D | Slide: classification and regression "aim to make predictions based on input features". | A: clustering "does not use predefined labels". B describes classification. C: the unsupervised method is clustering. | Part 1 |
| 8 | C | "Response variable" is a name for y, together with "dependent variable" and "predicted variable". | A, B and D are the three slide names for x: "the independent variable, the explanatory variable or the predictor variable". | Part 2, What regression is |
| 9 | B | "Usually we take the variable which we can control more easily as the independent variable." The supervisor controls the number of parcels. | A (loading time) is what the company wants to predict. So it is y, the dependent variable. | Part 2, What regression is |
| 10 | A | b1 = Sxy / Sxx = 45 / 18 = 2.50. | B (0.40) is Sxx / Sxy, the formula upside down. C is 45 − 18. D is 45 + 18. | Part 2, least squares |
| 11 | C | b0 = ȳ − b1·x̄ = 22 − 3 × 5 = 7. | A (37) adds instead of subtracts. B (4.4) is ȳ / x̄. D (−7) has the wrong sign. | Part 2, least squares |
| 12 | A | Predicted y = 12 + 4 × 6 = 36. Residual = actual − predicted = 40 − 36 = 4. | B (−4) is predicted − actual. C (36) is the predicted value, not the residual. | Part 2 (yᵢ = b0 + b1·xᵢ + eᵢ) |
| 13 | B | Step 3 on the slide: "Do a validation of your least square regression line. Examine the residuals." | A and C are steps 1 and 2. They are already done. D belongs to decision trees. | Part 2, Steps |
| 14 | B | "Do a split between training data and test data." "We should never test a model on the same data that was used to build it." | C changes the model, but the test would still use the same data. A leaves no data to build the model. | Part 2, Validation |
| 15 | D | The slide's exponential curve is y = b0·b1^x. | B is the polynomial. C is the sinusoidal curve. A is the straight line. | Part 2, Curve fitting |
| 16 | C | y = 50 + 8 × 8 = 114. The fitted line is not limited to the data range, so it can be extended to month 8. | B (106) is month 7. A (98) is month 6, the last month of the data. D (122) is month 9. | Part 2, Forecasting |
| 17 | A | Both accuracies are low. The model is "too general": underfitting ("too simple to explain the variance"). | B (overfitting) shows very high training accuracy and low test accuracy. Here training accuracy is low too. D (a deep tree) leads to overfitting. | Part 3, table |
| 18 | D | Few fraud cases and very many normal cases: "Imbalanced classes cause problems (e.g. in fraud detection …)". | A and B are about how simple or complex the model is, not about the class counts. | Part 3 |
| 19 | B | Slide: "Classifiers can be evaluated by its accuracy. False negative and false positive rates are vital." | A belongs to association rules. D belongs to decision trees. C belongs to linear regression. | Part 3 |
| 20 | A | This is the slide description of the logistic function, "also called the sigmoid function". | C: the exponential curve is one of the curve-fitting forms in the regression part. It is not the S-shaped curve. Logistic regression only "has an exponential function embedded". | Part 4; Words you need |
| 21 | C | "Three or more categories without ordering" = multinomial. | B (ordinal) needs ordered categories, such as a rating from 1 to 5. A (binary) allows only two outcomes. | Part 4, Three types |
| 22 | D | z = −3 + 0.5 × 10 = 2. p = 1 / (1 + e^(−2)) = 1 / 1.1353 = 0.88. | A (0.12) uses z = −2, a sign mistake. C (0.73) is the value for z = 1. B (0.50) is the value for z = 0. | Part 4, Worked example |
| 23 | A | P(Y = 0) = 1 − P(Y = 1) = 1 − 0.35 = 0.65. Because P(Y = 1) = 0.35 is below 0.5, the model predicts class 0. | B has the right number but the wrong class. C and D forget to subtract from 1. | Part 4, From linear to logistic |
| 24 | C | The prediction changes where p = 0.5, and p = 0.5 when z = 0. So −6 + 0.2x = 0, and x = 6 / 0.2 = 30. | B (25) gives z = −1 and p = 0.27, still class 0. D (35) gives z = 1 and p = 0.73, but the model already predicts class 1 from age 30. | Part 4 ("0.5 when z = 0") |
| 25 | D | It is the opposite of a slide disadvantage: logistic regression "can only be used to predict discrete functions". A price is continuous. | A, B and C are three of the four advantages on the slide. | Part 4, Advantages and disadvantages |
| 26 | B | "Linear regression predicts a continuous value. Logistic regression predicts a class … or binary outcome." | A swaps the two. C: both learn from known outcomes. D: both "are part of a 'family' called general linear model". | Part 4; Easy to mix up |
| 27 | C | "Leaf nodes represent class labels or class distribution." | A is an internal node. B is a branch. | Part 5, Structure |
| 28 | A | Stop condition: "All the instances have the same target attribute value." The node becomes a leaf with that class. | D is the normal step, but only when the node is still mixed. Here there is nothing left to separate. | Part 5, ID3 |
| 29 | A | Slide: "finding the minimal decision tree consistent with the data is NP-hard". | B: the recursive algorithm is only "a greedy heuristic search for a simple tree, but cannot guarantee optimality". | Part 5, ID3 |
| 30 | B | Occam's Razor: "Given a number of competing hypotheses, the simplest one is preferable." | A (the greedy heuristic) is how ID3 searches for a tree. It is not the principle that says a simple tree is better. | Part 5, credit-risk example |
| 31 | D | Slide: "The information gain of an attribute A is the expected reduction in entropy caused by partitioning on this attribute." | B (weighted average entropy) is what is still left after the split. C (entropy) measures one set, not the reduction. | Part 6, Information gain |
| 32 | C | p = 3/12 = 0.25 and 9/12 = 0.75. H = −0.25·log2(0.25) − 0.75·log2(0.75) = 0.500 + 0.311 = 0.81. | A (0.25) is only the proportion of "buy". D (1.00) is for a 50 : 50 node. | Part 6, Entropy (1 : 3 row) |
| 33 | B | Each class has p = 5/20 = 0.25. H = 4 × 0.25 × log2(4) = 4 × 0.25 × 2 = 2 bits. | A (1 bit) is the largest value for two classes only. D (4) is the number of classes, not log2 of it. | Part 6, Entropy table |
| 34 | D | Weighted = (4/10)(0) + (6/10)(1.0) = 0.60. | B (0.50) is the plain average of 0 and 1. It ignores the sizes of the subsets. | Part 6, Information gain |
| 35 | A | H(parent) = 1 (5 : 5). Weighted = (5/10)(0.722) + (5/10)(0.722) = 0.722. Gain = 1 − 0.722 = 0.28. | B (0.72) stops at the weighted entropy. D (1.72) adds instead of subtracts. | Part 6; Easy to mix up |
| 36 | D | "ID3 chooses the attribute with the highest gain." 0.31 is the largest gain. | C (Gender, 0.01) is the lowest gain. Low entropy in the child nodes is good, but low gain is bad. | Part 6 |
| 37 | B | Sorted labels: No, No, Yes, Yes, No. The label changes between 35 and 50, so (35 + 50)/2 = 42.5. The other change is between 65 and 90, which gives 77.5. | A (27.5) and C (57.5) are mid-points where the label does not change. D (52.0) is the mean of the five values. | Part 7, Continuous attributes |
| 38 | A | Pre-pruning decides "during the building process when to stop". "Fixed depth of trees" is one of its two slide methods. | B (post-pruning) "waits until the full decision tree has built". C and D are post-pruning techniques. | Part 7, Pruning |
| 39 | C | Slide: test the accuracy with the subtree replaced, "then replace it when the accuracy is not worse than before". | A describes post-pruning. B describes subtree replacement, not raising. D describes pre-pruning. | Part 7, Pruning |
| 40 | D | It is the opposite of a slide strength: trees "can handle continuous and categorical independent variables". | A, B and C are slide weaknesses. | Part 7, Strengths and weaknesses |

---

## Section B — True or False (25 questions, 1 mark each)

**1.** Clustering is a method of unsupervised learning because it does not use predefined labels.

**2.** Regression predicts discrete labels or categories, and classification predicts continuous values.

**3.** The slides list three major types of data mining techniques.

**4.** In y = F(x), y is called the dependent variable, the response variable or the predicted variable.

**5.** A straight-line model y = b0 + b1x has two parameters to find.

**6.** The least-squares slope is b1 = Sxx / Sxy.

**7.** The first step in a regression analysis is to examine the scatterplot of the data.

**8.** Curve fitting is a more general term than regression.

**9.** According to the slides, there is one single best way of forecasting.

**10.** When regression is used for forecasting, time is usually the x variable.

**11.** In classification, the class labels in the training data act as a teacher for the algorithm.

**12.** Overfitting means that the model is too general and does not look into specific features.

**13.** Imbalanced classes cause problems, for example in fraud detection, where there are few fraudsters and many non-fraud data points.

**14.** On the slides, the log-odds of a probability p are written as log(p / (1 − p)).

**15.** The sigmoid function can give an output of exactly 0 or exactly 1.

**16.** Ordinal logistic regression is used for three or more categories without ordering.

**17.** In binary logistic regression, P(Y = 0 | X) = 1 − P(Y = 1 | X).

**18.** Logistic regression should be used when the number of observations is smaller than the number of features.

**19.** In a decision tree, a branch represents an outcome of the test at an internal node.

**20.** Larger decision trees are typically more accurate than smaller trees.

**21.** The basic decision-tree algorithm stops splitting only when there are no more attributes.

**22.** Partitions with high entropy lead to high information gain.

**23.** A symbol with a smaller probability has higher self-information.

**24.** In subtree replacement, an entire subtree is raised onto another node.

**25.** Decision trees can handle both continuous and categorical independent variables.

### Answers — Section B

**Quick key:** 1 T · 2 F · 3 F · 4 T · 5 T · 6 F · 7 T · 8 T · 9 F · 10 T · 11 T · 12 F · 13 T · 14 T · 15 F · 16 F · 17 T · 18 F · 19 T · 20 F · 21 F · 22 F · 23 T · 24 F · 25 T (13 true, 12 false)

| Q | T/F | Reason (for a false statement: the corrected statement) |
|---|---|---|
| 1 | T | Slide: "Unlike classification and regression, clustering does not use predefined labels. Thus, a method of unsupervised learning." (Part 1) |
| 2 | F | The pair is swapped. Classification predicts discrete labels or categories. Regression predicts continuous values. (Part 1) |
| 3 | F | Wrong number. There are four: classification, regression, clustering, and association and correlation analysis. (Part 1) |
| 4 | T | Slide wording. The names for x are independent, explanatory and predictor variable. (Part 2) |
| 5 | T | The two parameters are b0 (intercept) and b1 (slope). Slide: "linear function: 2 parameters". (Part 2) |
| 6 | F | The formula is upside down. b1 = Sxy / Sxx: cross products of x and y over squares of x. (Part 2) |
| 7 | T | Step 1: "Examine the scatterplot of the data" (linear? outliers? transformation needed?). (Part 2, Steps) |
| 8 | T | Slide: curve fitting "is a more general term than regression". It covers polynomial, sinusoidal and exponential curves. (Part 2) |
| 9 | F | Slide: "there is no single best way of forecasting". (Part 2, Forecasting) |
| 10 | T | Slide: "If we have one of the two variables as time, usually x will become time". The fitted line then shows the trend. (Part 2, Forecasting) |
| 11 | T | Slide: "Algorithms use the 'class' labels in the training as a teacher." (Part 3) |
| 12 | F | That is underfitting. Overfitting is when "we model the training data too well" and end up "modelling noise". (Part 3) |
| 13 | T | Slide example, word for word. The slides hope for "equal numbers in each category". (Part 3) |
| 14 | T | Slide: "Log-Odds=log(p/1−p)". Logistic regression assumes that the log-odds are linear in x: ln(p / (1 − p)) = b0 + b1·x. (Part 4, From linear to logistic; Disadvantages) |
| 15 | F | It maps any real number into a value between 0 and 1, "but never exactly at those limits". (Part 4) |
| 16 | F | Ordinal = "three or more categories with ordering". Without ordering it is multinomial. (Part 4, Three types) |
| 17 | T | Slide formula for the binary case. The two probabilities add up to 1. (Part 4) |
| 18 | F | In that case it "should not be used, otherwise it may lead to overfit". (Part 4, Disadvantages) |
| 19 | T | Slide: "Branch represents an outcome of the test." There is one branch for each value. (Part 5) |
| 20 | F | Slide: "Larger trees are typically less accurate than smaller trees." (Part 5) |
| 21 | F | "Only" is wrong. There are three stop conditions: all instances have the same target value; no more attributes; no more instances. (Part 5, ID3) |
| 22 | F | Slide: "Partitions with low entropy lead to high gain." (Part 6) |
| 23 | T | Self-information is −log2 P. A smaller P gives a larger value. Slide: "the symbol with smaller probability has higher self information". (Part 6) |
| 24 | F | The pair is swapped. In subtree replacement the "entire subtree is replaced by a single leaf node". Raising onto another node is subtree raising. (Part 7) |
| 25 | T | It is one of the four slide strengths. (Part 7) |

---

## Section C — Short questions (15 questions, 2–6 marks each)

**C1 (3 marks).** Define data mining. Use the slide wording.

**C2 (4 marks).** FreshBasket is an online grocery shop in Hong Kong. Its data team has four jobs. Identify the data mining technique that fits each job.

- (a) Predict next week's sales revenue (HK$) from the advertising budget.
- (b) Decide whether each new customer will be a "one-time buyer" or a "repeat buyer". Past customers are already labelled.
- (c) Put 80,000 customers into groups of similar shoppers. No labels exist.
- (d) Find which products are often bought in the same order.

**C3 (2 marks).** Distinguish between classification and clustering.

**C4 (6 marks).** A tutorial centre in Mong Kok records, for five weeks, the number of leaflets it gave out (x, in thousands) and the number of new students (y).

| Week | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| x (leaflets, '000) | 2 | 3 | 5 | 6 | 9 |
| y (new students) | 11 | 13 | 18 | 21 | 32 |

Calculate the least-squares line y = b0 + b1x. Then predict the number of new students when 8,000 leaflets are given out.

**C5 (3 marks).** List the three steps in a regression analysis.

**C6 (4 marks).** An analyst at a Hong Kong retailer has 300 weekly records of advertising spend and sales. He fits a regression line with all 300 records. Then he checks the line against the same 300 records and tells his manager: "The model is proven."

- (a) Explain what is wrong, using the slide wording. (2 marks)
- (b) Recommend what he should do. (2 marks)

**C7 (3 marks).** A gym chain fits the line y = 30 + 2.5x, where x is the hours of street promotion in a week and y is the number of new members in that week.

- (a) Calculate the predicted y for a week with 12 hours of promotion. (1 mark)
- (b) In that week the gym in fact got 55 new members. Calculate the residual. (1 mark)
- (c) Explain in one sentence what b1 = 2.5 means. (1 mark)

**C8 (4 marks).** A telecom company tests two churn classifiers.

| Model | Accuracy on training data | Accuracy on test data |
|---|---|---|
| A | 97% | 64% |
| B | 61% | 59% |

Identify the problem of each model and explain it with the slide wording.

**C9 (5 marks).** An online shop has a logistic regression model for "customer uses the coupon" (class 1). The coefficients are b0 = −2.4 and b1 = 0.08, where x is the number of app visits last month.

- (a) Calculate P(use) for a customer with 40 app visits. (3 marks)
- (b) State P(not use) and the class that the model predicts. (2 marks)

**C10 (3 marks).** Identify the type of logistic regression that fits each task.

- (a) Predict whether a loan will "default" or "not default".
- (b) Predict which of three phone brands a customer will choose. The brands have no order.
- (c) Predict a customer's satisfaction level: "low", "medium" or "high".

**C11 (4 marks).** State TWO advantages and TWO disadvantages of logistic regression.

**C12 (3 marks).** ID3 is building a loan-approval tree. For each node below, state what the algorithm does and which stopping rule applies.

- (a) Node P holds 9 records. All of them are "approve".
- (b) Node Q holds 4 records: 3 "approve" and 1 "reject". Every attribute has already been used on the path to this node.
- (c) Node R is split on District. One value of District is "Islands", but no training record at node R has this value.

**C13 (5 marks).** A node holds 10 customers: 4 "upgrade" and 6 "not upgrade". The attribute Has app splits them like this:

| Has app | Upgrade | Not upgrade |
|---|---|---|
| Yes | 3 | 1 |
| No | 1 | 5 |

Calculate the information gain of Has app (log base 2).

**C14 (4 marks).** A bank wants to use the continuous attribute Age in a decision tree. Seven customers are sorted by age:

| Age | 22 | 27 | 31 | 38 | 45 | 52 | 60 |
|---|---|---|---|---|---|---|---|
| Buys fund | No | No | Yes | Yes | No | No | Yes |

- (a) State the slide rule for choosing candidate thresholds. (1 mark)
- (b) Calculate all the candidate thresholds for Age. (3 marks)

**C15 (4 marks).** Distinguish between pre-pruning and post-pruning. For each one, state the two methods given on the slides.

### Answers — Section C

**C1.** (3 marks: one for each part of the definition)

1. Data mining is "the process of discovering patterns, trends, and useful information" (1)
2. "from large sets of data" (1)
3. "using statistical, mathematical, and computational techniques". (1)

In plain words: digging useful patterns out of big data. The marker checks the three parts: what you find, where you find it, and how. *Note part: Words you need; Part 1.*

**C2.** (4 marks: one for each technique)

1. (a) **Regression.** The target is a number. Regression "predicts continuous values". (1)
2. (b) **Classification.** The target is a category and the past customers carry labels. Classification "predicts discrete labels or categories". (1)
3. (c) **Clustering.** It will "group similar data points together into clusters" and it "does not use predefined labels". (1)
4. (d) **Association (and correlation) analysis.** It finds frequent patterns: "what items are frequently purchased together". (1)

How to decide fast: Is there a target column? If yes, is it a number (regression) or a category (classification)? If there is no target, is the task "find groups" (clustering) or "bought together" (association)? *Note part: Part 1.*

**C3.** (2 marks)

1. Classification predicts the class of a new case. It learns from training data that already has class labels (the labels act "as a teacher"), so it makes "predictions based on known outcomes". (1)
2. Clustering "does not use predefined labels". It groups similar data points and "finds hidden patterns or groupings", so it is "a method of unsupervised learning". (1)

*Note part: Part 1; Easy to mix up.*

**C4.** (6 marks: one for each step)

| x | y | x − x̄ | y − ȳ | (x − x̄)² | (x − x̄)(y − ȳ) |
|---|---|---|---|---|---|
| 2 | 11 | −3 | −8 | 9 | 24 |
| 3 | 13 | −2 | −6 | 4 | 12 |
| 5 | 18 | 0 | −1 | 0 | 0 |
| 6 | 21 | 1 | 2 | 1 | 2 |
| 9 | 32 | 4 | 13 | 16 | 52 |
| Σ = 25 | Σ = 95 | | | Σ = 30 | Σ = 90 |

1. x̄ = 25 / 5 = 5 and ȳ = 95 / 5 = 19. (1)
2. Sxx = 9 + 4 + 0 + 1 + 16 = 30. (1)
3. Sxy = 24 + 12 + 0 + 2 + 52 = 90. (1)
4. b1 = Sxy / Sxx = 90 / 30 = 3.00. (1)
5. b0 = ȳ − b1·x̄ = 19 − 3 × 5 = 4.00. The line is y = 4 + 3x. (1)
6. For x = 8: y = 4 + 3 × 8 = 28 new students. (1)

Check with the shortcut formulas: Σx² = 155 and Σxy = 565. Sxx = 155 − 25²/5 = 155 − 125 = 30. Sxy = 565 − (25 × 95)/5 = 565 − 475 = 90. Both ways agree. In plain words: each extra 1,000 leaflets brings about 3 more students. *Note part: Part 2, least squares and worked forecast.*

**C5.** (3 marks)

1. Examine the scatterplot of the data. Does the relationship look linear? Are there outliers? Do we need a transformation? (1)
2. Assuming a linear function looks appropriate, estimate the regression parameters by the method of least squares. (1)
3. Do a validation of the least-squares line: examine the residuals. Is there evidence of a more complicated relationship, say a polynomial? (1)

Memory line: look, fit, check. *Note part: Part 2, Steps.*

**C6.** (4 marks: 2 + 2)

1. (a) "We should never test a model on the same data that was used to build it." (1)
2. (a) The reason: "this would be confirming a hypothesis with the same hypothesis". The check cannot show "how well our models will perform" on new weeks. (1)
3. (b) "Do a split between training data and test data." Build the model on the training data only. (1)
4. (b) Pass the test (validation) data through the model and measure the error there. After that, "try model in the real world". (1)

*Note part: Part 2, Validation.*

**C7.** (3 marks)

1. (a) y = 30 + 2.5 × 12 = 60 new members. (1)
2. (b) Residual = actual − predicted = 55 − 60 = −5. The real point lies 5 below the line. (1)
3. (c) b1 is the slope: each extra hour of promotion adds about 2.5 new members per week. (1)

A common mistake is to give the residual as +5. The model is yᵢ = b0 + b1·xᵢ + eᵢ, so eᵢ = actual − predicted. *Note part: Part 2, least squares.*

**C8.** (4 marks)

1. Model A is **overfitting**: very high accuracy on training data, low accuracy on test data. (1)
2. Slide wording: "we model the training data too well" and "end up modelling noise and facets of the training data in great detail". So it does not generalize to unseen samples. (1)
3. Model B is **underfitting**: low accuracy on both sets. (1)
4. Slide wording: "the model is too general and don't look into specific features"; it is "too simple to explain the variance". (1)

*Note part: Part 3, Overfitting vs underfitting.*

**C9.** (5 marks: 3 + 2)

1. (a) z = b0 + b1·x = −2.4 + 0.08 × 40 = −2.4 + 3.2 = 0.8. (1)
2. (a) P(use) = 1 / (1 + e^(−z)) = 1 / (1 + e^(−0.8)). (1)
3. (a) = 1 / (1 + 0.4493) = 1 / 1.4493 = 0.69. (1)
4. (b) P(not use) = 1 − 0.69 = 0.31. (1)
5. (b) 0.69 ≥ 0.5, so the model predicts class 1: the customer will use the coupon. (1)

Quick check: z is positive, so p must be above 0.5. If your answer is below 0.5, you lost the minus sign in e^(−z). *Note part: Part 4, Worked example.*

**C10.** (3 marks)

1. (a) **Binary** logistic regression: the response "has only two possible outcomes". (1)
2. (b) **Multinomial** logistic regression: "three or more categories without ordering". (1)
3. (c) **Ordinal** logistic regression: "three or more categories with ordering" (low < medium < high). (1)

*Note part: Part 4, Three types.*

**C11.** (4 marks: any two advantages and any two disadvantages, 1 mark each)

Advantages:

1. It "performs well when the dataset is linearly separable". (1)
2. It "is less prone to over-fitting" (but it can overfit in high-dimensional datasets). (1)
3. It gives "a measure of how relevant a predictor (coefficient size) is, but also its direction of association (positive or negative)". (1)
4. It is "easier to implement, interpret and very efficient to train". (1)

Disadvantages:

1. Its main limitation is "the assumption of linearity between the independent variable and the log-odds" of the dependent variable. (1)
2. If the number of observations is smaller than the number of features, it "should not be used, otherwise it may lead to overfit". (1)
3. It "can only be used to predict discrete functions": the dependent variable is restricted to a discrete set. (1)

*Note part: Part 4, Advantages and disadvantages.*

**C12.** (3 marks)

1. (a) The algorithm stops and makes node P a leaf labelled "approve", because "all the instances have the same target attribute value". (1)
2. (b) The algorithm stops, because "there are no more attributes" to test. Node Q becomes a leaf although it is still mixed. In the slide pseudocode this leaf is labelled with the disjunction of the classes that are left (approve or reject). (1)
3. (c) The algorithm stops on the "Islands" branch, because "there are no more instances" to split there. (1)

Memory line: same class, no attributes, no instances. *Note part: Part 5, ID3.*

**C13.** (5 marks)

1. H(parent) = −(4/10)·log2(4/10) − (6/10)·log2(6/10) = 0.529 + 0.442 = 0.971. (1)
2. H(Has app = yes) = −(3/4)·log2(3/4) − (1/4)·log2(1/4) = 0.311 + 0.500 = 0.811. (1)
3. H(Has app = no) = −(1/6)·log2(1/6) − (5/6)·log2(5/6) = 0.431 + 0.219 = 0.650. (1)
4. Weighted entropy = (4/10)(0.811) + (6/10)(0.650) = 0.324 + 0.390 = 0.714. (1)
5. Gain(Has app) = 0.971 − 0.714 = 0.257 ≈ **0.26**. (1)

The three entropies are the 2 : 3, 1 : 3 and 1 : 5 rows of the two-class entropy table in the note. Do not stop at step 4: the gain is the parent entropy minus the weighted entropy. *Note part: Part 6; ID3 method, seven steps.*

**C14.** (4 marks: 1 + 3)

1. (a) Sort the examples by the attribute. The candidate thresholds are "the mid-point between the values where the label changes". (1)
2. (b) No → Yes between 27 and 31: (27 + 31) / 2 = **29**. (1)
3. (b) Yes → No between 38 and 45: (38 + 45) / 2 = **41.5**. (1)
4. (b) No → Yes between 52 and 60: (52 + 60) / 2 = **56**. (1)

There is no threshold between 22 and 27, between 31 and 38, or between 45 and 52, because the label does not change there. After this, tests such as (Age < 29) and (Age > 29) are added to the attribute set, and the tree algorithm "works just as before". *Note part: Part 7, Continuous attributes.*

**C15.** (4 marks)

1. Pre-pruning (forward pruning): "we decide during the building process when to stop adding attributes" (possibly based on their information gain). (1)
2. Its two methods: a fixed depth of the tree; check the number of instances in a subset. (1)
3. Post-pruning (backward pruning): it "waits until the full decision tree has built and then prunes the attributes". (1)
4. Its two techniques: subtree replacement (an "entire subtree is replaced by a single leaf node") and subtree raising (an "entire subtree is raised onto another node"). (1)

In plain words: pre-pruning stops early; post-pruning cuts back later. *Note part: Part 7, Pruning.*

---

## Section D — Long questions (4 questions, 8–15 marks each)

**D1 (15 marks). Business case: a decision tree with ID3.**

KowloonBean is a coffee chain in Hong Kong. It sent a coupon to 12 customers of its loyalty app and recorded who used it. The marketing team wants a decision tree that predicts "Coupon used".

| ID | Age group | Tier | Day | Coupon used |
|---|---|---|---|---|
| 1 | Young | Gold | Weekday | Yes |
| 2 | Young | Basic | Weekend | Yes |
| 3 | Young | Gold | Weekend | Yes |
| 4 | Young | Basic | Weekday | Yes |
| 5 | Middle | Gold | Weekday | Yes |
| 6 | Middle | Basic | Weekend | No |
| 7 | Middle | Gold | Weekend | Yes |
| 8 | Middle | Basic | Weekday | Yes |
| 9 | Senior | Basic | Weekday | No |
| 10 | Senior | Gold | Weekend | Yes |
| 11 | Senior | Basic | Weekend | No |
| 12 | Senior | Gold | Weekday | No |

- (a) Calculate the entropy of the whole table and the information gain of Age group. Show your steps. (6 marks)
- (b) You are given Gain(Tier) = 0.09 and Gain(Day) = 0.00. Which attribute does ID3 choose as the root? Draw the first split and write the instance IDs under each branch. (3 marks)
- (c) For each branch of your split, state what ID3 does next and why. (2 marks)
- (d) The finished tree classifies all 12 training records correctly, but it does badly on 200 new customers.
  - (i) Give two reasons from the slides why this ID3 tree overfits. (2 marks)
  - (ii) The analyst then replaces the whole "Senior" subtree by one leaf. Name this technique and state how, in practice, she decides whether to keep the change. (2 marks)

**D2 (14 marks). Business case: regression and forecasting.**

SwiftBox runs parcel lockers in Hong Kong. The table shows the number of parcels it handled per week (in hundreds) in its first 7 weeks.

| Week x | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Parcels y ('00) | 20 | 23 | 27 | 26 | 31 | 35 | 34 |

- (a) Identify the dependent variable and the independent variable. Explain why this use of regression is called forecasting. (2 marks)
- (b) Calculate the least-squares line y = b0 + b1x. Show a working table. (5 marks)
- (c) Forecast the number of parcels in week 9, and explain what b1 means for the manager. (2 marks)
- (d) State the aim of forecasting and TWO other points that the slides make about forecasting. (3 marks)
- (e) The analyst thinks that growth is slowing down, so a straight line may be the wrong model. Which step of a regression analysis would show this, and which more general approach could she use? (2 marks)

**D3 (13 marks). Business case: logistic regression.**

CityLink Bank wants to predict whether a credit-card customer will accept a personal-loan offer (1 = accept, 0 = not accept) from the customer's monthly income x (in HK$'000).

- (a) A trainee suggests fitting a straight line (linear regression) to the 0/1 outcomes. Explain why this is not suitable and what logistic regression does instead. (3 marks)
- (b) The fitted logistic model has b0 = −4.5 and b1 = 0.1. Calculate the probability of acceptance for customer P (income 30) and for customer Q (income 60). Classify each customer. (4 marks)
- (c) Explain what the positive sign of b1 tells the bank. Then find the income at which the prediction changes from "not accept" to "accept". (2 marks)
- (d) In another project the bank has only 40 customer records but 120 input features. Should it use logistic regression? Explain with the slides. (2 marks)
- (e) State the TWO data preparation points on the slides for logistic regression. (2 marks)

**D4 (12 marks). Theory: decision trees.**

- (a) Describe the structure of a decision tree. State what an internal node, a branch and a leaf node represent. (3 marks)
- (b) State the THREE key requirements for using decision trees. (3 marks)
- (c) Decision tree generation consists of two phases. Name and describe each phase. (2 marks)
- (d) Explain why the ID3 algorithm is called a "greedy heuristic" and why it cannot promise the smallest tree. (2 marks)
- (e) A retailer wants a tree (i) to give shop staff rules that they can read, and (ii) to predict the exact amount in HK$ that a customer will spend. State whether a decision tree suits each aim. Quote the slides. (2 marks)

### Answers — Section D

**D1.** Mark split: (a) 6, (b) 3, (c) 2, (d)(i) 2, (d)(ii) 2.

**(a) Entropy and information gain of Age group (6 marks)**

1. Whole table: 8 Yes and 4 No. H(S) = −(8/12)·log2(8/12) − (4/12)·log2(4/12) = 0.390 + 0.528 = **0.918**. (1)

| Age group | IDs | Yes | No | Entropy |
|---|---|---|---|---|
| Young | 1, 2, 3, 4 | 4 | 0 | 0 (pure) |
| Middle | 5, 6, 7, 8 | 3 | 1 | −(3/4)·log2(3/4) − (1/4)·log2(1/4) = 0.311 + 0.500 = 0.811 |
| Senior | 9, 10, 11, 12 | 1 | 3 | 0.811 (same 1 : 3 mix) |

2. H(Young) = 0. (1)
3. H(Middle) = 0.811. (1)
4. H(Senior) = 0.811. (1)
5. Weighted entropy = (4/12)(0) + (4/12)(0.811) + (4/12)(0.811) = 0 + 0.270 + 0.270 = **0.541**. (1)
6. Gain(Age group) = H(S) − weighted entropy = 0.918 − 0.541 = 0.377 ≈ **0.38**. (1)

**(b) Root and first split (3 marks)**

1. Compare the gains: Age group 0.38, Tier 0.09, Day 0.00. Age group has the highest information gain, so ID3 selects it as the root. (1)
2. The drawing has the root "Age group" and one branch for each value: Young, Middle, Senior. (1)
3. The correct instance IDs are under each branch. (1)

```
                    Attribute: Age group
          ┌────────────────┼─────────────────┐
     (Value: Young)   (Value: Middle)   (Value: Senior)
     Instance IDs:    Instance IDs:     Instance IDs:
      1, 2, 3, 4       5, 6, 7, 8        9, 10, 11, 12
     4 Yes, 0 No      3 Yes, 1 No       1 Yes, 3 No
```

For checking only (you do not need to write this): Tier gives Gold = 5 Yes, 1 No (H = 0.650) and Basic = 3 Yes, 3 No (H = 1), so the weighted entropy is 0.825 and the gain is 0.918 − 0.825 = 0.09. Day gives Weekday = 4 Yes, 2 No and Weekend = 4 Yes, 2 No, the same mix as the whole table, so the gain is 0.

**(c) What ID3 does next (2 marks)**

1. Young branch: all four records are "Yes". ID3 stops and makes a leaf "Yes", because "all the instances have the same target attribute value". (1)
2. Middle and Senior branches: the records are still mixed. ID3 repeats the process recursively for each child. It uses only the records of that branch and the attributes that are left (Tier and Day), and it splits on the one with the highest gain. (1)

**(d)(i) Why this tree overfits (2 marks)**

1. "The ID3 algorithm grows each branch of the tree just deeply enough to perfectly classify the training examples." So it also learns the noise in the training data. (1)
2. "The number of training examples is too small to produce a representative sample": there are only 12 records. (The slides' other reason, noise in the data, also earns this mark.) (1)

**(d)(ii) The technique (2 marks)**

1. It is **subtree replacement**, a post-pruning (backward pruning) technique: the "entire subtree is replaced by a single leaf node". (1)
2. In practice she tests the accuracy with the subtree replaced. She keeps the change "when the accuracy is not worse than before". (1)

*Note part: Part 6 (root attribute example); "The ID3 method — seven steps"; Part 7 (overfitting, pruning).*

**D2.** Mark split: (a) 2, (b) 5, (c) 2, (d) 3, (e) 2.

**(a) Variables and forecasting (2 marks)**

1. y, the number of parcels, is the dependent (response, predicted) variable. x, the week number, is the independent (explanatory, predictor) variable. (1)
2. One of the two variables is time ("usually x will become time"). Finding the effect of time on a variable and extending the line into the future "refers to 'Forecasting'". (1)

**(b) Least-squares line (5 marks)**

| x | y | x² | xy |
|---|---|---|---|
| 1 | 20 | 1 | 20 |
| 2 | 23 | 4 | 46 |
| 3 | 27 | 9 | 81 |
| 4 | 26 | 16 | 104 |
| 5 | 31 | 25 | 155 |
| 6 | 35 | 36 | 210 |
| 7 | 34 | 49 | 238 |
| Σx = 28 | Σy = 196 | Σx² = 140 | Σxy = 854 |

1. n = 7. x̄ = 28 / 7 = 4. ȳ = 196 / 7 = 28. (1)
2. Sxx = Σx² − (Σx)² / n = 140 − 28² / 7 = 140 − 112 = 28. (1)
3. Sxy = Σxy − (Σx)(Σy) / n = 854 − (28 × 196) / 7 = 854 − 784 = 70. (1)
4. b1 = Sxy / Sxx = 70 / 28 = 2.50. (1)
5. b0 = ȳ − b1·x̄ = 28 − 2.5 × 4 = 18.00. The line is **y = 18 + 2.5x**. (1)

**(c) Forecast and meaning of b1 (2 marks)**

1. Week 9: y = 18 + 2.5 × 9 = 40.5 hundred, which is about 4,050 parcels. (1)
2. b1 = 2.5 is the slope: the number of parcels grows by about 250 each week. The manager can use this trend to plan lockers and staff. (1)

**(d) Forecasting (3 marks)**

1. Aim: "to make the best possible predictions for future events, minimise errors, and provide the most reliable information possible". (1)
2. Any two of the following, 1 mark each: (2)
   - "There is no single best way of forecasting."
   - Forecasts "might be long, medium or short term".
   - Forecasting provides "valuable information for management decisions".
   - It "does not (necessarily) use the most sophisticated and obscure mathematics".

**(e) A curve instead of a line (2 marks)**

1. Step 3, the validation of the line: "Examine the residuals. Is there evidence that a more complicated relationship (say a polynomial) should be considered". (1)
2. Curve fitting, "a more general term than regression". She could fit a polynomial y = b0 + b1x + b2x² (or an exponential or sinusoidal curve). (1)

*Note part: Part 2 (least squares, steps, curve fitting, worked forecast).*

**D3.** Mark split: (a) 3, (b) 4, (c) 2, (d) 2, (e) 2.

**(a) Why not a straight line (3 marks)**

1. A straight line through 0/1 data gives predictions below 0 and above 1. These values cannot be probabilities. (1)
2. So it is "necessary to restrict the value range for the prediction between 0 and 1". (1)
3. Logistic regression keeps the linear score z = b0 + b1x but puts it through the logistic (sigmoid) function, an S-shaped curve that maps any real number into a value between 0 and 1. The output is a probability, which is then snapped to class 0 or class 1. (1)

**(b) Two probabilities (4 marks)**

1. z(P) = −4.5 + 0.1 × 30 = −1.5 and z(Q) = −4.5 + 0.1 × 60 = 1.5. (1)
2. P(accept, income 30) = 1 / (1 + e^(1.5)) = 1 / (1 + 4.4817) = 1 / 5.4817 = **0.18**. (1)
3. P(accept, income 60) = 1 / (1 + e^(−1.5)) = 1 / (1 + 0.2231) = 1 / 1.2231 = **0.82**. (1)
4. Customer P: 0.18 < 0.5, so class 0 (not accept). Customer Q: 0.82 ≥ 0.5, so class 1 (accept). (1)

A useful check: z = −1.5 and z = +1.5 give 0.18 and 0.82, and these add up to 1. The S-curve is symmetric around z = 0.

**(c) Sign of b1 and the turning point (2 marks)**

1. b1 is positive, so the direction of association is positive: a higher income gives a higher probability of accepting the loan. (1)
2. The prediction changes where p = 0.5, which is where z = 0. −4.5 + 0.1x = 0, so x = 45. From an income of HK$45,000 the model predicts "accept". (1)

**(d) 40 records and 120 features (2 marks)**

1. No, the bank should not use logistic regression here. (1)
2. Slide: "If the number of observations are lesser than the number of features, Logistic Regression should not be used, otherwise it may lead to overfit." Here 40 is less than 120. (1)

**(e) Preparing the data (2 marks)**

1. **Binary output variable.** Logistic regression "is intended for binary (two-class) classification problems". It predicts the probability of the default class, which is snapped into 0 or 1. (1)
2. **Remove noise.** It "assumes no error in the output variable (y)", so remove outliers and possibly misclassified instances from the training data. (1)

*Note part: Part 4 (from linear to logistic, worked example, preparing data, advantages and disadvantages).*

**D4.** Mark split: (a) 3, (b) 3, (c) 2, (d) 2, (e) 2.

**(a) Structure (3 marks)**

A decision tree is "a flow-chart-like tree structure".

1. An internal node "denotes a test on an attribute". (1)
2. A branch "represents an outcome of the test". There is one branch for each value. (1)
3. Leaf nodes "represent class labels or class distribution". (1)

**(b) Key requirements (3 marks)**

1. **Attribute-value description:** each case "must be expressible in terms of a fixed collection of properties or attributes (e.g., hot, mild, cold)". (1)
2. **Predefined classes (target values):** the target "has discrete/categorical output values". (1)
3. **Sufficient data:** "enough training cases should be provided to learn the model". (1)

**(c) Two phases (2 marks)**

1. **Tree construction:** "at start, all the training examples are at the root"; then the examples are partitioned "recursively based on selected attributes". (1)
2. **Tree pruning:** "identify and remove branches that reflect noise or outliers". (1)

**(d) Greedy heuristic (2 marks)**

1. At each node ID3 chooses "the most useful (Greedy) attribute for classifying examples". This is the attribute with the highest information gain at that node. It decides one node at a time. (1)
2. "Finding the minimal decision tree consistent with the data is NP-hard." So the recursive algorithm is only "a greedy heuristic search for a simple tree, but cannot guarantee optimality". (1)

**(e) Does a tree suit the two aims? (2 marks)**

1. (i) Yes. Trees "can generate understandable rules": "decision trees represent rules, which can be understood by humans". Each path from the root to a leaf can be read as an "if … then …" rule. (1)
2. (ii) No. A tree is "not suitable for prediction of continuous attribute". An amount in HK$ is a continuous value, so regression fits this aim better. (1)

*Note part: Part 5 (structure, key requirements, two phases, ID3); Part 7 (strengths and weaknesses).*

---

## Section E — Understand it, do not just memorise it (6 questions)

**E1.** The slides say that a model must never be tested on the data that built it. Why? Use a fully grown ID3 tree to explain what would go wrong.

**E2.** Why does logistic regression need the sigmoid function? What would happen if a bank simply fitted a straight line to 0/1 outcomes?

**E3.** Why does ID3 choose the attribute with the highest information gain? What would happen if it chose the attributes at random?

**E4.** What could go wrong if a company uses very strict pre-pruning, for example "depth 1 only"? Use the KowloonBean table of question D1 to explain.

**E5.** The slides say that "partitions with low entropy lead to high gain". Why is this true? What is the largest gain an attribute can have at a node, and what does a gain of 0 mean?

**E6.** BI4 names four data mining techniques but teaches only two of them in detail. How does this lecture connect to lecture BI5, and how can you tell from an exam scenario which lecture's methods to use?

### Answers — Section E

**E1.** ID3 "grows each branch of the tree just deeply enough to perfectly classify the training examples". So a full tree is almost always right on the data that built it. That score only repeats what the tree has memorised; the slides call this "confirming a hypothesis with the same hypothesis". The slide graph shows the danger: as the tree gets more nodes, the training accuracy keeps rising, but the test accuracy peaks early and then falls. If you judged by training accuracy, you would always choose the biggest and most overfitted tree. Only data that was "kept back as test/validation data" shows whether the model can generalize to unseen samples. *Note part: Part 2, Validation; Part 7, Overfitting in trees.*

**E2.** The outcome is a class, 0 or 1, and the model should give a probability. A straight line has no upper or lower limit. Suppose a line gave p = −0.5 + 0.03 × age (an invented line, only to show the idea): at age 10 it gives −0.2 and at age 60 it gives 1.3, and these cannot be probabilities. The slides say it is "necessary to restrict the value range for the prediction between 0 and 1". The sigmoid keeps the same linear score z = b0 + b1x but squashes it: z = 0 gives 0.5, a large positive z gives almost 1, and a large negative z gives almost 0. Then the probability is rounded at 0.5 to give a crisp class. *Note part: Part 4, From linear to logistic.*

**E3.** A random choice still produces a tree that fits the training table, but the slides warn that "the tree can grow huge". Huge trees are "hard to understand", and "larger trees are typically less accurate than smaller trees". Occam's Razor says that "the simplest one is preferable", so the goal is a tree "as small as possible". Finding the truly smallest tree is NP-hard, so ID3 takes a shortcut: at each node it picks the attribute that makes the child nodes purest, which is the attribute with the highest information gain. Pure child nodes become leaves at once, so the tree stays short. Because the choice is greedy (best for this node only), the tree is usually small, but ID3 "cannot guarantee optimality". *Note part: Part 5, credit-risk example and ID3.*

**E4.** Pre-pruning stops the tree while it is being built, so the tree stays small. The risk is written on the slide: "Sometimes attributes individually do not contribute much to a decision, but combined, they may have a significant impact." The D1 table shows this. At the root, Day has a gain of 0.00, so it looks useless. But inside the Senior branch (1 Yes, 3 No, H = 0.811), Day gives Weekday = 2 No (pure) and Weekend = 1 Yes, 1 No (H = 1), so the weighted entropy is 0.5 and the gain is 0.811 − 0.5 = 0.31. A rule such as "depth 1 only" stops after Age group and never finds this, so the Senior branch stays mixed and the tree may be too general (underfitting); post-pruning avoids this because it builds the full tree first and cuts back afterwards. *Note part: Part 7, Pruning.*

**E5.** The formula is Gain(A) = H(C) − Σ (|Cᵢ| / |C|)·H(Cᵢ). The first term, the entropy of the parent node, is the same for every attribute. So an attribute can only win by making the second term small, and that means child nodes with low entropy. The best case is when every child is pure: the weighted entropy is 0 and the gain equals H(parent), the largest value possible (1 bit for a 50 : 50 node). A gain of 0 means that the children are just as mixed as the parent, so the attribute tells nothing new at this node (in D1, Day at the root turns 8 : 4 into 4 : 2 and 4 : 2). This is also why you must not stop at the weighted entropy in an exam: the gain is the parent entropy minus that number. *Note part: Part 6, Information gain; Easy to mix up.*

**E6.** Slide 2 lists four types of data mining: classification, regression, clustering, and association and correlation analysis. BI4 teaches the two that predict a known outcome: regression for a number, and classification (logistic regression and decision trees) for a category. Both need training data in which the answer is already known; the class labels act "as a teacher". Lecture BI5 (Data Mining 2) takes the other two: clustering with k-means, and association rules with support and confidence, like the Diaper → Beer [0.5%, 75%] rule that BI4 only shows. Clustering "does not use predefined labels", so it is unsupervised: it "finds hidden patterns or groupings". In an exam scenario, look for a target column: if there is one, choose a BI4 method; if there is none and the task is "find groups" or "bought together", choose a BI5 method. *Note part: Part 1; the summary table in "The lecture in one minute"; lecture note 10 (BI5).*

---

## The ten most likely questions from this bank

| Rank | Question (e.g. C4) | Why it is likely |
|---|---|---|
| 1 | D1 | An ID3 question was worth 20 marks in each of the last two finals: the gain of one attribute, the root, the first split with instance IDs, then overfitting and pruning. D1 has the same shape with a new table. |
| 2 | C13 | It is the core of every ID3 question: parent entropy, entropy of each subset, weighted average, subtract. Most of the marks of a tree question are here. |
| 3 | C15 | The 2025-26 final asked for overfitting and two fixes. Pre-pruning and post-pruning, with their methods, are the model answer. |
| 4 | C4 | Linear regression has not yet been set as a long question. A five-point fit gives six clear method marks. |
| 5 | C9 | Logistic regression has not yet been set either. The sigmoid calculation is short and easy to mark: z, formula, value, class. |
| 6 | D2 | Forecasting with time on the x-axis is the slides' own worked example, and it turns easily into a business case. |
| 7 | C2 | "Which technique fits this business problem" is the examiner's favourite form (the 2023-24 final asked how data mining can be applied to several tasks). |
| 8 | C8 | Overfitting against underfitting, read from training and test accuracy. It fits an MCQ, a true/false item or a 4-mark part. |
| 9 | D3 | It joins the three things the slides stress about logistic regression: why the sigmoid is needed, a probability calculation, and the limits of the method. |
| 10 | C14 | Thresholds for a continuous attribute are a tiny calculation that fits a 3–4 mark part of a tree question. |

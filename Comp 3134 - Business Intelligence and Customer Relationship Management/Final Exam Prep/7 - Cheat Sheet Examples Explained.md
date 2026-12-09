# COMP3134 — The Cheat Sheet Examples, Explained Step by Step

> Written 9 Dec 2026. This file takes every worked example on the cheat sheet and shows where each number comes from.
> Each step uses the same pattern: **Because** (the reason) → **Therefore** (the number or the decision).
> Every number in this file was computed by script. Examples marked *PP* are from a past paper. Examples marked *my numbers* are mine, made to show a method.

## How to use this file

1. Put the cheat sheet next to this file.
2. Read one example. Cover the "Therefore" parts and try to produce each number yourself.
3. Look at the box "What you write in the exam". That is the short form that earns the marks.

| # | Example | Where on the cheat sheet |
|---|---|---|
| 1 | Mean, median, quartiles, variance, SD (27 ages, PP) | Side 1, column 1, "Centre and spread" |
| 2 | Frequency table and cumulative chart (20 waiting times, PP) | Side 1, column 1, "Frequency table" |
| 3 | Sampling numbers: skip interval and margin of error | Side 1, column 1, "Sampling" |
| 4 | Paired t-test (30 students, PP) | Side 1, column 2, first grey box |
| 5 | Independent t-test (caffeine) | Side 1, column 2, second grey box |
| 6 | A/B test numbers: conversion rate, uplift, MDE | Side 1, column 2, "A/B testing" |
| 7 | Linear regression (6 months of prices) | Side 1, column 2, "Linear regression" |
| 8 | Logistic regression (height 150 cm) | Side 1, column 2, "Logistic regression" |
| 9 | K-means (6 points, K = 2) | Side 1, column 2, "K-means" |
| 10 | ID3 decision tree: entropy and information gain (two data sets, one PP) | Side 1, column 3, "ID3 decision tree" |
| 11 | Apriori (5 transactions, PP) and the pruning step | Side 1, column 3, "Apriori" |
| 12 | User-based recommender: Pearson similarity and a prediction | Side 1, column 3, "Recommenders" |
| 13 | Item-based recommender: adjusted cosine | Side 1, column 3, "Recommenders" |
| 14 | Segment-profit case (top 20% of customers, PP) | Side 2, column 3, "Segment-profit case" |

---

## Example 1 — Mean, median, quartiles, variance and SD (27 ages, PP)

**The question.** The ages of 27 customers are given. Find the mean, median, mode, midrange, Q1, Q3, IQR, variance and standard deviation.

**The data (sorted, n = 27).** 13, 15, 16, 16, 19, 20, 20, 21, 22, 22, 25, 25, 25, 25, 30, 33, 33, 35, 35, 35, 35, 36, 40, 45, 46, 52, 70.

### Step by step

1. **Sort the data.** **Because** the median and the quartiles are *positions* in the ordered list, **therefore** nothing can start before the data are in order. Here they are already sorted.
2. **Mean.** **Because** the mean is the total shared equally, I add all values: Σx = 809. **Therefore** mean = 809 ÷ 27 = **29.96**.
3. **Median.** **Because** n = 27 is odd, there is one middle value, at position (27 + 1) ÷ 2 = 14. **Therefore** the median is the 14th value = **25**. Check: 13 values come before it in the list and 13 come after it.
4. **Mode.** **Because** 25 appears 4 times and 35 also appears 4 times, and no value appears more often, **therefore** there are two modes, **25 and 35**. The data are bimodal.
5. **Midrange.** **Because** the midrange is the point halfway between the smallest and the largest value, **therefore** midrange = (13 + 70) ÷ 2 = **41.5**.
6. **Q1.** **Because** the course rule is position = (n + 1) ÷ 4 = 28 ÷ 4 = 7, a whole number, **therefore** Q1 is the 7th value = **20**.
7. **Q3.** **Because** position = 3(n + 1) ÷ 4 = 3 × 28 ÷ 4 = 21, **therefore** Q3 is the 21st value = **35**.
8. **IQR.** **Because** the IQR is the width of the middle half of the data, **therefore** IQR = Q3 − Q1 = 35 − 20 = **15**.
9. **Variance.** **Because** this is a sample, I divide by n − 1 = 26, not by n. **Because** subtracting the mean 27 times is slow, I use the shortcut: Σx² − (Σx)² ÷ n = 28,595 − 809² ÷ 27 = 28,595 − 24,240.04 = 4,354.96. **Therefore** s² = 4,354.96 ÷ 26 = **167.50**.
10. **Standard deviation.** **Because** the variance is in "years squared", I take the square root to return to years. **Therefore** s = √167.50 = **12.94**.
11. **Shape.** **Because** the mean (29.96) is larger than the median (25), **therefore** the data are positively (right) skewed. The value 70 pulls the mean up but does not move the median.

### When the position is not a whole number (my numbers)

Data (sorted, n = 10): 4, 7, 8, 10, 12, 15, 18, 21, 25, 30.

- **Median.** **Because** n = 10 is even, the position is (10 + 1) ÷ 2 = 5.5, between the 5th and 6th values. **Therefore** median = (12 + 15) ÷ 2 = **13.5**.
- **Q1.** **Because** the position is 11 ÷ 4 = 2.75, which is not whole, the course rule is to average the two neighbours (the 2nd and the 3rd value). **Therefore** Q1 = (7 + 8) ÷ 2 = **7.5**.
- **Q3.** **Because** the position is 3 × 11 ÷ 4 = 8.25, **therefore** Q3 = average of the 8th and 9th values = (21 + 25) ÷ 2 = **23.0**. IQR = 23.0 − 7.5 = **15.5**.

> **What you write in the exam** (for the variance): s² = [Σx² − (Σx)² ÷ n] ÷ (n − 1) = [28,595 − 809² ÷ 27] ÷ 26 = 167.50, so s = √167.50 = 12.94 years.

> **Watch out.** (Σx)² is the total squared (809² = 654,481). Σx² is each value squared, then added (28,595). They are different numbers. On the calculator use σₙ₋₁, not σₙ.

---

## Example 2 — Frequency table and cumulative chart (20 waiting times, PP)

**The question.** The waiting times in minutes of 20 patients are given. Complete the frequency table, draw the cumulative frequency chart, and say how many patients waited 14 minutes or less.

**The data (n = 20).** 2, 10, 4, 5, 11, 9, 12, 6, 7, 18, 5, 12, 4, 17, 8, 8, 21, 8, 13, 3.

| Class (minutes) | Values that fall in it | Frequency f | Relative frequency f ÷ n | Cumulative frequency |
|---|---|---|---|---|
| 0–4 | 2, 4, 4, 3 | 4 | 4 ÷ 20 = 0.20 | 4 |
| 5–9 | 5, 9, 6, 7, 5, 8, 8, 8 | 8 | 8 ÷ 20 = 0.40 | 12 |
| 10–14 | 10, 11, 12, 12, 13 | 5 | 5 ÷ 20 = 0.25 | 17 |
| 15–19 | 18, 17 | 2 | 2 ÷ 20 = 0.10 | 19 |
| 20–24 | 21 | 1 | 1 ÷ 20 = 0.05 | 20 |
| Total | | 20 | 1.00 | |

### Step by step

1. **Tally.** **Because** every value must be counted once and only once, I go through the data in order and put each value in its class. **Therefore** the frequencies are 4, 8, 5, 2, 1. Check: they add up to 20 = n.
2. **Relative frequency.** **Because** it is the share of all patients in that class, I divide each frequency by n = 20. **Therefore** the first class is 4 ÷ 20 = 0.20. Check: the column adds up to 1.00.
3. **Cumulative frequency.** **Because** it counts everyone up to the top of the class, I keep a running total: 4, then 4 + 8 = 12, then 12 + 5 = 17, and so on. **Therefore** the last value must be 20 = n.
4. **"14 minutes or less".** **Because** 14 is the upper limit of the class 10–14, the answer is the cumulative frequency of that class. **Therefore** **17 patients** waited 14 minutes or less. And "more than 14 minutes" = 20 − 17 = 3 patients.
5. **The chart.** **Because** a cumulative frequency belongs to the *upper* limit of its class, the points are (upper limit, cumulative frequency): (4, 4), (9, 12), (14, 17), (19, 19), (24, 20). **Therefore** I plot these points and join them. The line can only rise or stay level. Label both axes.
6. **Class width.** **Because** the width is the gap between two lower limits in a row, **therefore** width = 5 − 0 = 5 minutes.

> **Watch out.** A value on a boundary goes in one class only (here the classes are 0–4 and 5–9, so 5 goes in the second). If your frequencies do not add up to n, a value was missed or counted twice.

---

## Example 3 — Sampling numbers: skip interval and margin of error

### Systematic sampling

**The question.** A list has 100,000 customers and you want a sample of 1,000. How do you pick them?

1. **Skip interval.** **Because** the sample must be spread evenly over the whole list, I divide the list size by the sample size. **Therefore** k = N ÷ n = 100,000 ÷ 1,000 = **100**.
2. **Random start.** **Because** the method is only a probability method if the start is random, I pick a random number from 1 to 100, for example 23.
3. **Take every 100th.** **Therefore** the sample is customer 23, 123, 223, and so on.

### Margin of error

The cheat sheet says: n = 100 gives ±9.8%, n = 400 gives ±4.9%, n = 1,000 gives ±3.1%. These come from the usual formula for a 95% confidence level in the worst case (a 50/50 answer): margin = 1.96 × √(0.5 × 0.5 ÷ n).

| Sample size n | 1.96 × √(0.25 ÷ n) | Margin of error |
|---|---|---|
| 100 | 1.96 × 0.0500 | ±9.8% |
| 400 | 1.96 × 0.0250 | ±4.9% |
| 1,000 | 1.96 × 0.0158 | ±3.1% |
| 10,000 | 1.96 × 0.0050 | ±1.0% |

- **Because** only the sample size n is in the formula, and the population size is not, **therefore** a sample of 1,000 is about as accurate for Hong Kong as for the whole of China.
- **Because** n is under a square root, **therefore** you need 4 times the sample to halve the margin (100 → 400 takes ±9.8% to ±4.9%).

> **Watch out.** The exam is more likely to test the idea ("the margin of error does not depend on the population size") than the calculation.

---

## Example 4 — Paired t-test (30 students, PP)

**The question.** 30 students take an exam before an online study-skills workshop and a similar exam 8 weeks later. The mean difference (after − before) is 2 points. The standard deviation of the differences is 1 point. The critical value at the 0.05 level is 1.699. Is there a significant increase?

### Step by step

1. **Choose the test.** **Because** the *same* 30 students are measured twice, each "before" score belongs with one "after" score. **Therefore** this is a **paired-samples t-test**, and the data to analyse are the 30 differences.
2. **Hypotheses.** **Because** H0 always says "nothing is happening", H0: the mean difference is 0 (μd = 0). **Because** the question asks about an *increase*, the test has one direction. **Therefore** H1: μd > 0, a one-tailed test.
3. **Degrees of freedom.** **Because** there are 30 pairs, and one degree of freedom is used to estimate the mean, **therefore** df = 30 − 1 = **29**.
4. **Standard error.** **Because** an average of 30 differences varies much less than one single difference, I divide the SD by √n. **Therefore** standard error = 1 ÷ √30 = 1 ÷ 5.4772 = **0.1826**.
5. **The t value.** **Because** t counts how many standard errors the observed mean difference is away from 0 (what H0 expects), **therefore** t = (2 − 0) ÷ 0.1826 = **10.95**.
6. **Compare.** **Because** 10.95 is larger than the critical value 1.699, t lies in the rejection region. **Therefore** **reject H0**.
7. **Conclusion in words.** **Therefore** there is significant evidence that the scores increased after the workshop.
8. **"Is the increase important?"** **Because** the gain is only 2 points, and the workshop costs time and money, a result can be statistically significant without being practically significant. **Therefore** the management may still decide the workshop is not worth it. Also, there was no control group, so 8 more weeks of normal study may explain the gain.

> **What you write in the exam.** Paired-samples t-test, because the same students are measured twice. H0: μd = 0; H1: μd > 0. t = x̄d ÷ (sd ÷ √n) = 2 ÷ (1 ÷ √30) = 10.95. df = 29, critical value 1.699. Since 10.95 > 1.699, reject H0: the scores increased significantly.

> **Watch out.** n is the number of *pairs* (30), not the number of scores (60). "Do not reject H0" never means "H0 is true".

---

## Example 5 — Independent t-test (caffeine)

**The question.** Some people get caffeine and other people get a placebo. Then all do a mouse-tracking task. Does caffeine change the score?

| | Caffeine group | Control group |
|---|---|---|
| Number of people | n₁ = 9 | n₂ = 10 |
| Mean | 9.778 | 15.1 |
| Standard deviation | 4.1164 | 4.2805 |

### Step by step

1. **Choose the test.** **Because** the two groups are *different people*, no score in one group belongs with a score in the other. **Therefore** this is an **independent-samples t-test**.
2. **Hypotheses.** **Because** the question asks only whether caffeine *changes* the score (no direction), **therefore** H0: μ₁ = μ₂ and H1: μ₁ ≠ μ₂, a two-tailed test.
3. **Standard error.** **Because** each group mean has its own uncertainty (its variance divided by its size), and the two uncertainties add up, I compute s₁² ÷ n₁ = 4.1164² ÷ 9 = 16.9447 ÷ 9 = 1.8827 and s₂² ÷ n₂ = 4.2805² ÷ 10 = 18.3227 ÷ 10 = 1.8323. **Therefore** standard error = √(1.8827 + 1.8323) = √3.7150 = **1.93**.
4. **The t value.** **Because** t is the difference between the two means measured in standard errors, **therefore** t = (9.778 − 15.1) ÷ 1.93 = −5.322 ÷ 1.93 = **−2.76**.
5. **Degrees of freedom.** **Because** each group loses one degree of freedom, **therefore** df = 9 + 10 − 2 = **17**.
6. **Compare.** **Because** the test is two-tailed, I ignore the sign and compare |t| = 2.76 with the two-tailed critical value for df 17, which is 2.110. **Because** 2.76 > 2.110, **therefore** **reject H0**.
7. **Conclusion in words.** **Therefore** the two group means are different: caffeine has an effect on the task. The minus sign only shows that the caffeine group's mean is the lower one.

> **What you write in the exam.** Independent-samples t-test, because the two groups are different people. H0: μ₁ = μ₂; H1: μ₁ ≠ μ₂. t = (x̄₁ − x̄₂) ÷ √(s₁²/n₁ + s₂²/n₂) = (9.778 − 15.1) ÷ 1.93 = −2.76. df = 17, two-tailed critical value 2.110. Since 2.76 > 2.110, reject H0.

> **Watch out.** Square each SD *before* dividing by n. The slides print t = −2.758; with two decimals it is −2.76. Both are the same result.

---

## Example 6 — A/B test numbers: conversion rate, uplift and MDE

### Conversion rate and relative uplift (my numbers)

**The question.** Page A is shown to 5,000 visitors and gets 250 purchases. Page B is shown to 5,000 other visitors and gets 285 purchases. Find the two conversion rates and the relative uplift of B.

1. **Conversion rate of A.** **Because** the conversion rate is the share of visitors who buy, **therefore** rate A = 250 ÷ 5,000 = **5.0%**.
2. **Conversion rate of B.** **Therefore** rate B = 285 ÷ 5,000 = **5.7%**.
3. **Relative uplift.** **Because** the uplift says how much better B is *compared with A*, I divide the difference by A's rate. **Therefore** uplift = (5.7% − 5.0%) ÷ 5.0% = 0.7 ÷ 5.0 = **14%**.
4. **Two ways to say it.** The difference is 0.7 *percentage points*. The relative uplift is 14%. **Because** these are different numbers, **therefore** always say which one you mean.
5. **Is B really better?** **Because** some difference always appears by chance, the uplift alone proves nothing. **Therefore** look at the p-value: if p < 0.05, reject H0 ("A and B convert the same") and launch B. If p ≥ 0.05, the difference may be chance: run the test longer or try a new idea.

### Minimum detectable effect (MDE)

**The question.** The baseline conversion rate is 20% and the MDE is 5%. What rates can the test detect?

1. **Because** the MDE is *relative* to the baseline, the change is 5% of 20% = 1 percentage point.
2. **Therefore** the test can detect a rate of **19%** or **21%** (not 15% or 25%).
3. **Because** a smaller change is harder to tell apart from chance, **therefore** a smaller MDE needs a larger sample.

---

## Example 7 — Linear regression (6 months of prices)

**The question.** The price of a product in months 1 to 6 is given. Fit the line ŷ = b₀ + b₁x and forecast month 7.

| Month x | Price y | x² | x × y |
|---|---|---|---|
| 1 | 5.3 | 1 | 5.3 |
| 2 | 6.4 | 4 | 12.8 |
| 3 | 7.5 | 9 | 22.5 |
| 4 | 5.6 | 16 | 22.4 |
| 5 | 9.7 | 25 | 48.5 |
| 6 | 10.2 | 36 | 61.2 |
| **Σx = 21** | **Σy = 44.7** | **Σx² = 91** | **Σxy = 172.7** |

### Step by step

1. **Build the table.** **Because** the formulas need four totals, I add the columns x² and x × y and add up every column. **Therefore** Σx = 21, Σy = 44.7, Σx² = 91, Σxy = 172.7, with n = 6.
2. **Means.** **Therefore** x̄ = 21 ÷ 6 = 3.5 and ȳ = 44.7 ÷ 6 = 7.45.
3. **S<sub>xx</sub>.** **Because** S<sub>xx</sub> measures how spread out the x values are around their mean, **therefore** S<sub>xx</sub> = Σx² − (Σx)² ÷ n = 91 − 21² ÷ 6 = 91 − 73.5 = **17.5**.
4. **S<sub>xy</sub>.** **Because** S<sub>xy</sub> measures how x and y move together, **therefore** S<sub>xy</sub> = Σxy − (Σx)(Σy) ÷ n = 172.7 − 21 × 44.7 ÷ 6 = 172.7 − 156.45 = **16.25**. It is positive, so the price rises with time.
5. **Slope.** **Because** the slope is "movement together" divided by "spread of x", **therefore** b₁ = S<sub>xy</sub> ÷ S<sub>xx</sub> = 16.25 ÷ 17.5 = **0.9286**. Meaning: each month the price rises by about 0.93 on average.
6. **Intercept.** **Because** the least-squares line always passes through the point (x̄, ȳ), **therefore** b₀ = ȳ − b₁x̄ = 7.45 − 0.9286 × 3.5 = 7.45 − 3.25 = **4.20**.
7. **The line.** **Therefore** ŷ = 4.20 + 0.9286x.
8. **Forecast.** **Because** month 7 means x = 7, **therefore** ŷ = 4.20 + 0.9286 × 7 = 4.20 + 6.50 = **10.70**.
9. **A residual.** **Because** a residual is actual minus predicted, for month 4: predicted = 4.20 + 0.9286 × 4 = 7.91, **therefore** residual = 5.6 − 7.91 = **−2.31** (the real price was below the line).

> **What you write in the exam.** S<sub>xx</sub> = 91 − 21² ÷ 6 = 17.5. S<sub>xy</sub> = 172.7 − 21 × 44.7 ÷ 6 = 16.25. b₁ = 16.25 ÷ 17.5 = 0.9286. b₀ = 7.45 − 0.9286 × 3.5 = 4.20. ŷ = 4.20 + 0.9286x. Month 7: ŷ = 10.70.

> **Watch out.** Keep 4 decimals for b₁ until the end. Month 7 is just outside the data (1 to 6), which is acceptable; month 50 would not be.

---

## Example 8 — Logistic regression (height 150 cm)

**The question.** A model predicts whether a person is male (class 1) from height in cm. The coefficients are b₀ = −100 and b₁ = 0.6. Is a person of height 150 cm predicted to be male?

### Step by step

1. **The linear part.** **Because** logistic regression first computes a straight-line score z, **therefore** z = b₀ + b₁x = −100 + 0.6 × 150 = −100 + 90 = **−10**.
2. **The probability.** **Because** z can be any number but a probability must be between 0 and 1, the sigmoid function squeezes it. **Therefore** P = 1 ÷ (1 + e^(−z)) = 1 ÷ (1 + e^10) = 1 ÷ (1 + 22,026.47) = **0.0000454**.
3. **The class.** **Because** P is far below 0.5, **therefore** the model predicts class 0: **not male**.
4. **A shortcut.** **Because** z = 0 gives exactly P = 0.5, the sign of z already decides the class: z < 0 → class 0, z > 0 → class 1. Here the boundary is where −100 + 0.6x = 0, **therefore** x = 100 ÷ 0.6 = **166.67 cm**. Taller than that → predicted male.

### Where the small table on the cheat sheet comes from

| z | e^(−z) | P = 1 ÷ (1 + e^(−z)) |
|---|---|---|
| −2 | 7.3891 | 0.12 |
| −1 | 2.7183 | 0.27 |
| 0 | 1.0000 | 0.50 |
| 1 | 0.3679 | 0.73 |
| 2 | 0.1353 | 0.88 |

> **Watch out.** The sign inside the exponent is minus z. For z = −10 you compute e^(+10). Logistic regression is a *classification* method, even though its name says "regression".

---

## Example 9 — K-means (6 points, K = 2)

**The question.** Cluster the points A(1,1), B(2,1), C(4,3), D(5,4), E(1,2), F(4,4) into K = 2 clusters. Start with centroids c₁ = A and c₂ = B. Then find the SSE.

**The rule.** distance = √((x − cₓ)² + (y − c_y)²). **Because** the nearer centroid by distance is also the nearer by squared distance, the tables below show both; comparing the squared distances is enough to choose.

### Round 1: centroids c₁ = (1, 1), c₂ = (2, 1)

| Point | Distance² to c₁ | Distance to c₁ | Distance² to c₂ | Distance to c₂ | Nearest |
|---|---|---|---|---|---|
| A(1,1) | 0.00 | 0.00 | 1.00 | 1.00 | c₁ |
| B(2,1) | 1.00 | 1.00 | 0.00 | 0.00 | c₂ |
| C(4,3) | 13.00 | 3.61 | 8.00 | 2.83 | c₂ |
| D(5,4) | 25.00 | 5.00 | 18.00 | 4.24 | c₂ |
| E(1,2) | 1.00 | 1.00 | 2.00 | 1.41 | c₁ |
| F(4,4) | 18.00 | 4.24 | 13.00 | 3.61 | c₂ |

- **Assign.** **Because** each point joins its nearest centroid, **therefore** cluster 1 = {A, E} and cluster 2 = {B, C, D, F}. Example for C: to c₁ the squared distance is (4 − 1)² + (3 − 1)² = 9 + 4 = 13; to c₂ it is (4 − 2)² + (3 − 1)² = 4 + 4 = 8. 8 is smaller, so C joins c₂.
- **Update.** **Because** the new centroid is the mean of the points in its cluster, c₁ = ((1 + 1) ÷ 2, (1 + 2) ÷ 2) = (1, 1.5) and c₂ = ((2 + 4 + 5 + 4) ÷ 4, (1 + 3 + 4 + 4) ÷ 4) = (3.75, 3). **Therefore** the centroids moved, so I must assign again.

### Round 2: centroids c₁ = (1, 1.5), c₂ = (3.75, 3)

| Point | Distance² to c₁ | Distance to c₁ | Distance² to c₂ | Distance to c₂ | Nearest |
|---|---|---|---|---|---|
| A(1,1) | 0.25 | 0.50 | 11.56 | 3.40 | c₁ |
| B(2,1) | 1.25 | 1.12 | 7.06 | 2.66 | c₁ |
| C(4,3) | 11.25 | 3.35 | 0.06 | 0.25 | c₂ |
| D(5,4) | 22.25 | 4.72 | 2.56 | 1.60 | c₂ |
| E(1,2) | 0.25 | 0.50 | 8.56 | 2.93 | c₁ |
| F(4,4) | 15.25 | 3.91 | 1.06 | 1.03 | c₂ |

- **Assign.** **Because** B is now 1.12 from c₁ and 2.66 from c₂, B is nearer to c₁. **Therefore** B changes cluster: cluster 1 = {A, B, E}, cluster 2 = {C, D, F}.
- **Update.** **Therefore** c₁ = ((1 + 2 + 1) ÷ 3, (1 + 1 + 2) ÷ 3) = (1.33, 1.33) and c₂ = ((4 + 5 + 4) ÷ 3, (3 + 4 + 4) ÷ 3) = (4.33, 3.67).

### Round 3: centroids c₁ = (1.33, 1.33), c₂ = (4.33, 3.67)

| Point | Distance² to c₁ | Distance to c₁ | Distance² to c₂ | Distance to c₂ | Nearest |
|---|---|---|---|---|---|
| A(1,1) | 0.22 | 0.47 | 18.22 | 4.27 | c₁ |
| B(2,1) | 0.56 | 0.75 | 12.56 | 3.54 | c₁ |
| C(4,3) | 9.89 | 3.14 | 0.56 | 0.75 | c₂ |
| D(5,4) | 20.56 | 4.53 | 0.56 | 0.75 | c₂ |
| E(1,2) | 0.56 | 0.75 | 13.89 | 3.73 | c₁ |
| F(4,4) | 14.22 | 3.77 | 0.22 | 0.47 | c₂ |

- **Assign.** **Because** every point is still nearest to the centroid of its own cluster, no point changes. **Therefore** the algorithm has converged. **Stop.**

### SSE

**Because** the SSE adds the squared distance from every point to the centroid of its own cluster:

- Cluster 1 {A, B, E}, centroid (1.33, 1.33): 0.22 + 0.56 + 0.56 = 1.33.
- Cluster 2 {C, D, F}, centroid (4.33, 3.67): 0.56 + 0.56 + 0.22 = 1.33.
- **Therefore** SSE = 1.33 + 1.33 = **2.67**.

> **What you write in the exam.** One table per round (point, distance to c₁, distance to c₂, cluster), then the new centroids. Finish with "no point changes cluster, so the algorithm stops" and the final clusters.

> **Watch out.** Do not stop after one round. You must show a round in which nothing changes. Use the exact centroid (4/3, not 1.33) when you compute the SSE.

---

## Example 10 — ID3 decision tree: entropy and information gain

**The two formulas.** H(S) = −Σ p × log₂p. Gain(A) = H(S) − Σ (rows with that value ÷ all rows) × H(that value).

**What entropy means.** Entropy measures how mixed a group is. All one class → 0 (pure). Half and half → 1 (as mixed as two classes can be).

### Part A — "buys a computer": 14 rows, 9 Yes and 5 No

1. **Entropy of the whole table.** **Because** 9 of 14 rows are Yes and 5 of 14 are No, p(Yes) = 9/14 = 0.643 and p(No) = 5/14 = 0.357. **Therefore** H(S) = −0.643 × log₂(0.643) − 0.357 × log₂(0.357) = 0.410 + 0.531 = **0.940**. It is close to 1 **because** the table is close to half and half.
2. **With the lookup table.** **Because** the cheat sheet has a table of ready values, find "5:9" → .940. No logarithm is needed.
3. **Split by age.** The attribute age has three values. Count the classes inside each one:

| Age | Rows | Yes | No | Entropy | Why |
|---|---|---|---|---|---|
| ≤ 30 | 5 | 2 | 3 | 0.971 | table entry 2:3 |
| 31–40 | 4 | 4 | 0 | 0.000 | all Yes → pure → 0 |
| > 40 | 5 | 3 | 2 | 0.971 | table entry 2:3 |

4. **Weighted entropy.** **Because** a branch with more rows matters more, each entropy is multiplied by its share of the rows. **Therefore** weighted entropy = (5/14) × 0.971 + (4/14) × 0 + (5/14) × 0.971 = 0.347 + 0 + 0.347 = **0.694**.
5. **Information gain.** **Because** the gain is how much the mixing falls when we split, **therefore** Gain(age) = 0.940 − 0.694 = **0.246**.
6. **Choose the root.** The slides give the other gains: income 0.029, student 0.151, credit rating 0.048. **Because** 0.246 is the largest, **therefore** **age is the root**. The branch 31–40 is pure, so it becomes a leaf "Yes". The other two branches are split again, each with its own rows only.

### Part B — "go hiking" (PP): 8 rows, 4 Yes and 4 No

| ID | Weather | Temperature | Humidity | Go hiking |
|---|---|---|---|---|
| 1 | Sunny | Hot | High | No |
| 2 | Sunny | Hot | High | No |
| 3 | Overcast | Hot | High | Yes |
| 4 | Rainy | Mild | High | Yes |
| 5 | Rainy | Cool | Normal | Yes |
| 6 | Rainy | Cool | Normal | No |
| 7 | Overcast | Cool | Normal | Yes |
| 8 | Sunny | Mild | High | No |

1. **Entropy of the whole table.** **Because** there are 4 Yes and 4 No, the table is exactly half and half. **Therefore** H(S) = **1**.
2. **Gain of Temperature** (the paper asked for this):

| Temperature | IDs | Yes | No | Entropy |
|---|---|---|---|---|
| Hot | 1, 2, 3 | 1 | 2 | 0.918 |
| Mild | 4, 8 | 1 | 1 | 1.000 |
| Cool | 5, 6, 7 | 2 | 1 | 0.918 |

   **Because** each value has a share of the 8 rows, weighted entropy = (3/8) × 0.918 + (2/8) × 1.000 + (3/8) × 0.918 = 0.344 + 0.250 + 0.344 = 0.939. **Therefore** Gain(Temperature) = 1 − 0.939 = **0.061**. Temperature hardly helps.
3. **Gain of Weather:**

| Weather | IDs | Yes | No | Entropy | Why |
|---|---|---|---|---|---|
| Sunny | 1, 2, 8 | 0 | 3 | 0.000 | all No → pure → 0 |
| Overcast | 3, 7 | 2 | 0 | 0.000 | all Yes → pure → 0 |
| Rainy | 4, 5, 6 | 2 | 1 | 0.918 | table entry 1:2 |

   **Because** two of the three branches are pure, only Rainy adds anything: weighted entropy = (3/8) × 0 + (2/8) × 0 + (3/8) × 0.918 = 0.344. **Therefore** Gain(Weather) = 1 − 0.344 = **0.656**.
4. **Choose the root.** Gains: Weather 0.656, Temperature 0.061, Humidity 0.049 (the paper printed 0.046 for Humidity; use the paper's value if it gives one). **Because** Weather has the largest gain, **therefore** **Weather is the root**.
5. **Draw the first level.** **Because** a pure branch needs no more questions, it becomes a leaf:

```
                    Weather
        ┌──────────────┼──────────────┐
      Sunny         Overcast         Rainy
    IDs 1, 2, 8     IDs 3, 7      IDs 4, 5, 6
    all No → leaf  all Yes → leaf  2 Yes, 1 No → split again
```

6. **If the paper asks you to continue.** **Because** only the Rainy branch is still mixed, I repeat the method with rows 4, 5, 6 only. Their entropy is 0.918 (2 Yes, 1 No). Temperature: Mild {4} is pure, Cool {5, 6} has 1 Yes and 1 No (entropy 1) → weighted = (2/3) × 1 = 0.667 → gain = 0.918 − 0.667 = 0.252. Humidity gives the same split and the same gain. **Therefore** either can be used. Rows 5 and 6 have the same attribute values but different answers, so no attribute can separate them: that node stays mixed.

### Part C — three classes: 14 rows in classes 6 : 3 : 5

**Because** there are three classes, the entropy has three terms, one per class. From the second lookup table on the cheat sheet: 6/14 → 0.524, 3/14 → 0.476, 5/14 → 0.531. **Therefore** H = 0.524 + 0.476 + 0.531 = **1.531**.

**Because** three classes can be more mixed than two, an entropy above 1 is normal here. The largest possible value for three classes is log₂3 = 1.585.

### How to use the two lookup tables

- **Two classes:** count the classes in the node, for example 2 Yes and 5 No. Find "2:5" in the first table → .863. The order does not matter: 5:2 is the same.
- **A ratio that is not in the table:** simplify it first. 4:10 is the same as 2:5. 6:8 is the same as 3:4.
- **Three or more classes:** for each class find its fraction in the second table and add the values.
- **Not in either table:** use the calculator: log₂x = log x ÷ log 2.

> **What you write in the exam.** H(S) = … . For each value: counts and entropy. Weighted entropy = … . Gain = H(S) − weighted entropy = … . "The attribute with the largest gain is chosen as the root." Then draw the tree with the row IDs on each branch.

> **Watch out.** The weights are rows in the branch ÷ rows in the *current* node (8 at the root, 3 inside the Rainy branch). A pure branch has entropy 0, not 1.

---

## Example 11 — Apriori (5 transactions, PP)

**The question.** Minimum support = 60%. Minimum confidence = 90%. Find the frequent itemsets and the association rules.

| Transaction | Items |
|---|---|
| T1 | Laptop, Headphones, T-shirt |
| T2 | Laptop, Headphones, Coffee |
| T3 | Laptop, Smartphone, Headphones |
| T4 | Headphones, Jeans, Coffee |
| T5 | Laptop, Headphones, Jeans |

### Step by step

1. **Minimum count.** **Because** support is a share of all 5 transactions, 60% of 5 = 3. **Therefore** an itemset is frequent only if it appears in **at least 3 transactions**.
2. **C1: count every single item.** Headphones 5, Laptop 4, Coffee 2, Jeans 2, T-shirt 1, Smartphone 1.
3. **L1: keep the frequent items.** **Because** only Laptop (4) and Headphones (5) reach 3, **therefore** L1 = {Laptop}, {Headphones}. **Because** of the Apriori principle (an itemset that contains an infrequent item cannot be frequent), the other four items are dropped now and never used again.
4. **C2: make pairs from L1.** **Because** L1 has two items, there is only one pair: {Laptop, Headphones}. It appears in T1, T2, T3, T5, so its count is 4. **Therefore** support = 4 ÷ 5 = **80%** ≥ 60% → it is frequent → L2 = {Laptop, Headphones}.
5. **C3.** **Because** a 3-itemset needs at least three frequent items and there are only two, **therefore** no candidate exists. Stop.
6. **Rules.** **Because** an itemset of 2 items gives 2² − 2 = 2 rules, I test both. Confidence divides by the count of the *left* side:
   - Laptop → Headphones: 4 ÷ 4 = **100%** ≥ 90% → **accepted**. Every basket with a laptop also has headphones.
   - Headphones → Laptop: 4 ÷ 5 = **80%** < 90% → **rejected**. T4 has headphones but no laptop.
7. **Business meaning.** **Because** laptop buyers always buy headphones, **therefore** recommend or bundle headphones on the laptop page. Do not recommend laptops to every headphone buyer: that rule is weaker.

### The pruning step (slide example)

Transactions: {A, B, D}, {A, C, E}, {A, B, C, E}, {C, E}. Minimum count = 2.

1. **L1.** Counts: A 3, B 2, C 3, D 1, E 3. **Because** D appears once, **therefore** L1 = A, B, C, E.
2. **L2.** Counts of all pairs: AB 2, AC 2, AE 2, BC 1, BE 1, CE 3. **Therefore** L2 = AB, AC, AE, CE.
3. **C3 by joining.** **Because** two pairs are joined only when their first item is the same: AB + AC → ABC; AB + AE → ABE; AC + AE → ACE.
4. **Prune before counting.** **Because** every 2-item subset of a frequent 3-itemset must itself be frequent:
   - ABC contains BC, and BC is not in L2 (count 1) → **pruned**, no need to count it.
   - ABE contains BE, and BE is not in L2 (count 1) → **pruned**.
   - ACE contains AC, AE and CE, all in L2 → **keep**, then count it.
5. **L3.** ACE appears in {A, C, E} and {A, B, C, E} → count 2 ≥ 2. **Therefore** L3 = {A, C, E}.

> **What you write in the exam.** A table for each level: C1 with counts → L1 → C2 with counts → L2 → C3 (join, prune, count) → L3. Then every rule with its confidence and "accepted" or "rejected".

> **Watch out.** Support divides by *all* transactions. Confidence divides by the transactions that contain the *left* side. The two rules from one pair have the same support but can have different confidence.

---

## Example 12 — User-based recommender: Pearson similarity and a prediction

**The question.** Will Alice like Item5? Use user-based collaborative filtering.

| | Item1 | Item2 | Item3 | Item4 | Item5 |
|---|---|---|---|---|---|
| Alice | 5 | 3 | 4 | 4 | ? |
| User1 | 3 | 1 | 2 | 3 | 3 |
| User2 | 4 | 3 | 4 | 3 | 5 |
| User3 | 3 | 3 | 1 | 5 | 4 |
| User4 | 1 | 5 | 5 | 2 | 1 |

### Part A — similarity between Alice and User1

1. **Which items to use.** **Because** Alice has not rated Item5, the two users can only be compared on the items *both* rated. **Therefore** use Item1 to Item4.
2. **Means on those items.** **Because** some people rate high and some rate low, each rating is compared with that user's own average. Alice: (5 + 3 + 4 + 4) ÷ 4 = **4**. User1: (3 + 1 + 2 + 3) ÷ 4 = **2.25**.
3. **Differences from the mean:**

| | Item1 | Item2 | Item3 | Item4 |
|---|---|---|---|---|
| Alice − 4 | 1 | −1 | 0 | 0 |
| User1 − 2.25 | 0.75 | −1.25 | −0.25 | 0.75 |
| Product | 0.75 | 1.25 | 0.00 | 0.00 |

4. **Top of the fraction.** **Because** a product is positive when both users are on the same side of their own average, I add the products. **Therefore** top = 0.75 + 1.25 + 0.00 + 0.00 = **2**.
5. **Bottom of the fraction.** **Because** the result must be scaled to lie between −1 and 1, I divide by the sizes of the two rows of differences. Alice: √(1 + 1 + 0 + 0) = √2 = 1.414. User1: √(0.5625 + 1.5625 + 0.0625 + 0.5625) = √2.75 = 1.658. **Therefore** bottom = 1.414 × 1.658 = **2.345**.
6. **Similarity.** **Therefore** sim(Alice, User1) = 2 ÷ 2.345 = **0.85**. **Because** it is close to +1, User1 has almost the same taste as Alice (both like Item1 most and Item2 least), even though User1 gives lower numbers.

### Part B — the other users

| User | Similarity with Alice | Meaning |
|---|---|---|
| User1 | 0.85 | very similar taste |
| User2 | 0.71 (the slides print 0.70) | similar taste |
| User3 | 0.00 | no relation |
| User4 | −0.79 | opposite taste |

**Because** User1 and User2 have the highest similarity, **therefore** they are Alice's two nearest neighbours.

### Part C — predict Alice's rating of Item5

The slides give the formula. The number below is my computation with it.

1. **Start from Alice's own average.** **Because** the prediction must be on Alice's own scale, it starts at her mean, **4**.
2. **How much did each neighbour like Item5, compared with their own average?** **Because** a neighbour's rating only means something next to that neighbour's usual rating, I subtract each neighbour's own average over all five of their ratings. User1's mean = (3 + 1 + 2 + 3 + 3) ÷ 5 = 2.4, so 3 − 2.4 = **+0.6**. User2's mean = (4 + 3 + 4 + 3 + 5) ÷ 5 = 3.8, so 5 − 3.8 = **+1.2**. Both liked Item5 more than their usual item.
3. **Weight by similarity.** **Because** a more similar neighbour should count more: 0.85 × 0.6 + 0.70 × 1.2 = 0.51 + 0.84 = 1.35. Divide by the total weight 0.85 + 0.70 = 1.55 → 0.871.
4. **Add to Alice's mean.** **Therefore** pred(Alice, Item5) = 4 + 0.871 = **4.87**. **Because** 4.87 is well above her average of 4, **therefore** recommend Item5 to Alice.

> **Watch out.** The similarity uses only the items both users rated (so User1's mean is 2.25 there). Subtract each user's *own* mean, never one common mean.

---

## Example 13 — Item-based recommender: adjusted cosine

**The question.** Three users rated item a and item b. How similar are the two items?

| User | Item a | Item b | User's mean | a − mean | b − mean |
|---|---|---|---|---|---|
| Alice | 4 | 5 | 4.5 | −0.5 | 0.5 |
| Bob | 3 | 2 | 2.5 | 0.5 | −0.5 |
| Candy | 5 | 4 | 4.5 | 0.5 | −0.5 |

### Step by step

1. **What is compared.** **Because** this is item-based, the two things compared are the two item *columns*, across the users who rated both.
2. **Subtract each user's mean.** **Because** a 4 from a strict rater means more than a 4 from a generous rater, every rating is first compared with that *user's* own average (not the item's average). Alice's mean is (4 + 5) ÷ 2 = 4.5, so her item a becomes 4 − 4.5 = −0.5.
3. **Top of the fraction.** Multiply the two columns of differences user by user and add: (−0.5)(0.5) + (0.5)(−0.5) + (0.5)(−0.5) = **−0.75**.
4. **Bottom of the fraction.** Item a: √(0.25 + 0.25 + 0.25) = 0.866. Item b: the same, 0.866. **Therefore** bottom = 0.866 × 0.866 = **0.75**.
5. **Similarity.** **Therefore** sim(a, b) = −0.75 ÷ 0.75 = **−1**.
6. **Meaning.** **Because** every user who rated item a above their own average rated item b below it, the two items are liked in opposite ways. **Therefore** the similarity is −1, the lowest possible. Item b should not be recommended because someone liked item a.

### The item-based prediction (my numbers)

A user rated item i₁ = 4 and item i₂ = 2. Item p is similar to i₁ with 0.8 and to i₂ with 0.4.

**Because** the prediction is the user's own ratings, weighted by how similar each rated item is to item p, **therefore** pred = (0.8 × 4 + 0.4 × 2) ÷ (0.8 + 0.4) = 4.0 ÷ 1.2 = **3.33**. It is nearer to 4 than to 2 **because** item p is more similar to i₁.

> **Watch out.** Pearson (user-based) compares two *users* across items. Adjusted cosine (item-based) compares two *items* across users. Both subtract the *user's* mean.

---

## Example 14 — Segment-profit case (top 20% of customers, PP)

**The question.** An online shop has five customer segments. Find the profit of each segment, the total profit, and the share of the profit that comes from the top 20% of customers.

| Segment | Customers | Revenue per customer ($) | Cost to serve per customer ($) |
|---|---|---|---|
| VIP Premium | 3,000 | 8,500 | 1,200 |
| Regular Online Shoppers | 45,000 | 2,800 | 450 |
| Social Media Buyers | 52,000 | 1,200 | 380 |
| Occasional Bargain Hunters | 35,000 | 650 | 420 |
| One-time Purchasers | 15,000 | 380 | 350 |

### Step by step

1. **Profit per customer.** **Because** a customer's value is what is left after the cost of serving them, not what they spend, **therefore** profit per customer = revenue − cost to serve.
2. **Segment profit.** **Because** a segment has many customers, **therefore** segment profit = customers × profit per customer.

| Segment | Profit per customer ($) | Segment profit | Share of profit | Share of customers |
|---|---|---|---|---|
| VIP Premium | 8,500 − 1,200 = 7,300 | 3,000 × 7,300 = $21.90M | 12.2% | 2.0% |
| Regular Online Shoppers | 2,800 − 450 = 2,350 | 45,000 × 2,350 = $105.75M | 59.1% | 30.0% |
| Social Media Buyers | 1,200 − 380 = 820 | 52,000 × 820 = $42.64M | 23.8% | 34.7% |
| Occasional Bargain Hunters | 650 − 420 = 230 | 35,000 × 230 = $8.05M | 4.5% | 23.3% |
| One-time Purchasers | 380 − 350 = 30 | 15,000 × 30 = $0.45M | 0.3% | 10.0% |
| **Total** | | **$178.79M** | 100% | 150,000 customers |

3. **How many customers are the top 20%?** **Because** there are 150,000 customers in total, **therefore** 20% × 150,000 = **30,000 customers**.
4. **Who are they?** **Because** "top" means the most profitable individuals, I rank the segments by profit *per customer*: VIP (7,300) first, then Regular (2,350). **Because** VIP has only 3,000 customers, I still need 30,000 − 3,000 = 27,000 more. **Therefore** the top 20% = all 3,000 VIP + 27,000 of the Regular segment.
5. **Their profit.** **Therefore** 3,000 × 7,300 + 27,000 × 2,350 = $21.90M + $63.45M = **$85.35M**.
6. **Their share.** **Therefore** $85.35M ÷ $178.79M = **47.7%** of the total profit.
7. **Interpret.** **Because** the Pareto rule expects the top 20% to give about 80% of the profit, and here they give 47.7%, the value skew is less steep than Pareto, but it is still strong: 32% of the customers (VIP + Regular) give 71.4% of the profit. **Therefore** these two segments deserve the high-cost, personal service (tiered servicing), and the low-profit segments get low-cost channels.
8. **A low-profit segment.** **Because** One-time Purchasers earn only $30 each, the company should not spend on personal service for them. **Therefore** either migrate them (up-sell, loyalty offer, low-cost channel) or de-market them (fees, minimum order).

> **What you write in the exam.** The table above, then: "20% of 150,000 = 30,000 customers = 3,000 VIP + 27,000 Regular. Profit = $21.90M + $63.45M = $85.35M = 47.7% of $178.79M." Then one sentence of meaning.

> **Watch out.** Rank by profit *per customer*, not by segment profit (Regular has the largest segment profit only because it is a large segment). The top 20% can include only a *part* of a segment.

---

## The pattern behind every calculation

| Line | What it is | Example |
|---|---|---|
| 1 | The formula | t = x̄d ÷ (sd ÷ √n) |
| 2 | The numbers put in | = 2 ÷ (1 ÷ √30) |
| 3 | The answer, 2 decimals | = 10.95 |
| 4 | The meaning in words | 10.95 > 1.699, so reject H0: the scores increased |

A correct method with a wrong final number still earns most of the marks. A final number with no working earns few.

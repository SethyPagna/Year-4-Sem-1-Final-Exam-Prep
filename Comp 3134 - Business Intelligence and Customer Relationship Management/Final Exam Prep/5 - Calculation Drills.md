# COMP3134 Calculation Drills

> 42 calculation problems with full working, grouped by method. These are the question types that carried 65–80% of the long-question marks in past finals.
> Every answer in this file was computed by program, not by hand. All data sets are new (they are not in the notes, the mocks or the past papers).
> **How to use:** read the method box, do the drills on paper with only your A4 sheet and a calculator, then check the solutions at the end of the topic. Redo any drill you got wrong two days later.

Rules used everywhere, the same as in the lecture notes:

- Keep 3–4 decimals in the middle steps. Round the final answer to 2 decimals.
- Sample variance and standard deviation divide by n − 1.
- Quartile positions are (n + 1)/4 and 3(n + 1)/4. If the position is not a whole number, take the average of the two neighbouring values.
- Entropy uses log base 2: log₂x = log x ÷ log 2.
- Every calculation answer has four lines: formula, numbers put in, answer, one sentence of meaning.

| Topic | Drills | Lecture | Asked before |
|---|---|---|---|
| 1. Levels of measurement | 1.1 | BI2, CRM5 | 2025-26 final |
| 2. Frequency tables | 2.1–2.2 | BI2 | 2025-26 final |
| 3. Descriptive statistics | 3.1–3.4 | BI2 | 2024-25 final |
| 4. Sampling arithmetic | 4.1–4.3 | BI2 | never |
| 5. t-tests | 5.1–5.8 | BI3 | 2025-26 final |
| 6. A/B test numbers | 6.1 | BI3 | never |
| 7. Linear regression | 7.1–7.3 | BI4 | never |
| 8. Logistic regression | 8.1–8.3 | BI4 | never |
| 9. Entropy and ID3 | 9.1–9.4 | BI4 | 2024-25 and 2025-26 finals |
| 10. K-means | 10.1–10.4 | BI5 | never |
| 11. Apriori | 11.1–11.4 | BI5 | 2025-26 final |
| 12. Collaborative filtering | 12.1–12.3 | BI5 | formula printed in 2025-26 |
| 13. Customer segment profit | 13.1–13.2 | CRM3 | 2025-26 final |

---

## Topic 1 — Levels of measurement

### Method

Ask three questions in this order:

1. Are the values only names? → **nominal**. Names with an order? → **ordinal**. (Both are qualitative, so discrete/continuous is not applicable.)
2. Are the values numbers where differences have meaning? If zero means "none of it" and "twice as much" makes sense → **ratio**. If zero is only a point on the scale → **interval**.
3. For interval and ratio data: counted → **discrete**. Measured → **continuous**.

### Drill 1.1

Give the level of measurement of each item. If it is quantitative, say discrete or continuous.

1. The postal district of each customer
2. The number of complaints received each day
3. The star rating of a hotel (1 star to 5 stars)
4. The temperature of a server room in °C
5. The time needed to deliver an order, in minutes
6. T-shirt size (S, M, L, XL)
7. The customer ID number
8. The weight of a parcel in kilograms
9. The number of items in a shopping basket
10. The blood type of a patient
11. The exam grade (A, B, C, D, F)
12. The length of a phone call in seconds
13. The payment method (cash, card, e-wallet)
14. The number of times a customer visited the shop this month

### Solution 1.1

| # | Item | Level | Discrete / continuous | Reason |
|---|---|---|---|---|
| 1 | The postal district of each customer | Nominal | Not applicable | Labels with no order |
| 2 | The number of complaints received each day | Ratio | Discrete | Counted. Zero means no complaints. |
| 3 | The star rating of a hotel (1 star to 5 stars) | Ordinal | Not applicable | Ordered categories. The gap between stars is not equal. |
| 4 | The temperature of a server room in °C | Interval | Continuous | Measured. 0 °C does not mean "no temperature". |
| 5 | The time needed to deliver an order, in minutes | Ratio | Continuous | Measured. 40 minutes is twice 20 minutes. |
| 6 | T-shirt size (S, M, L, XL) | Ordinal | Not applicable | Ordered labels |
| 7 | The customer ID number | Nominal | Not applicable | A number used as a name. You cannot add or rank IDs. |
| 8 | The weight of a parcel in kilograms | Ratio | Continuous | Measured, with a natural zero |
| 9 | The number of items in a shopping basket | Ratio | Discrete | Counted |
| 10 | The blood type of a patient | Nominal | Not applicable | Labels with no order |
| 11 | The exam grade (A, B, C, D, F) | Ordinal | Not applicable | Ordered categories |
| 12 | The length of a phone call in seconds | Ratio | Continuous | Time is measured |
| 13 | The payment method (cash, card, e-wallet) | Nominal | Not applicable | Labels with no order |
| 14 | The number of times a customer visited the shop this month | Ratio | Discrete | Counted |

Trap: a Likert agreement scale is listed as ordinal in lecture BI2 and shown under interval-scale questions in lecture CRM5. Follow the wording of the question (see note 06).

---

## Topic 2 — Frequency tables

### Method

1. Put each value into its class. Cross each value off as you go.
2. Frequency = the count in the class. The frequencies must add up to n.
3. Relative frequency = frequency ÷ n. The relative frequencies add up to 1.
4. Cumulative frequency = the running total. The last one equals n.
5. Class width = range ÷ number of classes, rounded up. Width = the difference between two lower class limits.
6. "k or less" → read the cumulative frequency of the class that ends at k. "More than k" → n minus that value.

### Drill 2.1

A call centre recorded the length, in minutes, of 30 calls:

```
  3    7   12    5   18    9    2   14    6   11
 21    8    4   16    7   10   13    6    1    9
 23    5   12    8   17    6    3   10    7   15
```

(a) Complete a table with the classes 0–4, 5–9, 10–14, 15–19, 20–24: frequency, relative frequency, cumulative frequency, cumulative relative frequency.
(b) How many calls lasted 9 minutes or less?
(c) What percentage of the calls lasted 15 minutes or more?
(d) Describe how to draw the cumulative frequency chart.

### Drill 2.2

The number of orders on each of 25 days:

```
 12   35   27   41   19   33   58   24   46   30
 22   37   15   29   44   31   26   52   38   21
 34   28   47   17   36
```

(a) You want 5 classes. Find the class width.
(b) Build the frequency table (frequency, relative frequency, cumulative frequency). Start the first class at 10.
(c) Which class is the modal class (the class with the highest frequency)?
(d) On how many days were there fewer than 40 orders?

### Solutions — Topic 2

**2.1 (a)**

| Class | Values | Frequency | Relative frequency | Cumulative frequency | Cumulative relative frequency |
|---|---|---|---|---|---|
| 0–4 | 3, 2, 4, 1, 3 | 5 | 5/30 = 0.17 | 5 | 0.17 |
| 5–9 | 7, 5, 9, 6, 8, 7, 6, 9, 5, 8, 6, 7 | 12 | 12/30 = 0.40 | 17 | 0.57 |
| 10–14 | 12, 14, 11, 10, 13, 12, 10 | 7 | 7/30 = 0.23 | 24 | 0.80 |
| 15–19 | 18, 16, 17, 15 | 4 | 4/30 = 0.13 | 28 | 0.93 |
| 20–24 | 21, 23 | 2 | 2/30 = 0.07 | 30 | 1.00 |
| Total | | 30 | 1.00 | | |

**(b)** Cumulative frequency of the class 5–9 = **17 calls**.
**(c)** 15 minutes or more = classes 15–19 and 20–24 = 4 + 2 = 6 calls. 6/30 = **20.0%**. (Or 1 − 0.80 from the cumulative relative column.)
**(d)** x-axis = call length, at the upper class limits 4, 9, 14, 19, 24. y-axis = cumulative frequency. Plot (4, 5), (9, 17), (14, 24), (19, 28), (24, 30). Join the points. Start at 0 on the left. Label both axes. The line never goes down.

**2.2 (a)** Range = 58 − 12 = 46. Width = 46 ÷ 5 = 9.2 → round up to a convenient value → **10**.

**(b)**

| Class | Values | Frequency | Relative frequency | Cumulative frequency |
|---|---|---|---|---|
| 10–19 | 12, 19, 15, 17 | 4 | 4/25 = 0.16 | 4 |
| 20–29 | 27, 24, 22, 29, 26, 21, 28 | 7 | 7/25 = 0.28 | 11 |
| 30–39 | 35, 33, 30, 37, 31, 38, 34, 36 | 8 | 8/25 = 0.32 | 19 |
| 40–49 | 41, 46, 44, 47 | 4 | 4/25 = 0.16 | 23 |
| 50–59 | 58, 52 | 2 | 2/25 = 0.08 | 25 |
| Total | | 25 | 1.00 | |

**(c)** The modal class is **30–39** (frequency 8).
**(d)** Fewer than 40 = cumulative frequency of the class 30–39 = **19 days**.

---

## Topic 3 — Descriptive statistics

### Method

Sort the data first. Then:

| Measure | Formula |
|---|---|
| Mean | x̄ = Σx / n |
| Median | the (n + 1)/2-th value. For an even n, the average of the two middle values. |
| Mode | the most frequent value. Two modes = bimodal. |
| Range, midrange | max − min, (max + min)/2 |
| Q1, Q3 | the (n + 1)/4-th and the 3(n + 1)/4-th values. Not whole → average the two neighbours. |
| IQR | Q3 − Q1 |
| Sample variance | s² = Σ(x − x̄)² / (n − 1), with the shortcut Σ(x − x̄)² = Σx² − (Σx)²/n |
| Sample standard deviation | s = √s² |

Shape: mean > median → positive (right) skew. Mean < median → negative (left) skew. An extreme value moves the mean, the range and the SD. It hardly moves the median and the IQR.

### Drill 3.1

The number of items bought by 9 customers:

```
 12    7   15    4    7   23   10    8   13
```

Find the mean, median, mode, range, midrange, Q1, Q3, IQR, variance and standard deviation.

### Drill 3.2

The ages of 12 members of a gym:

```
 30   20   25   18   36   20   33   22   27   30   39   24
```

Find the mean, median, mode (and say if the data are unimodal or bimodal), Q1, Q3, IQR, variance and standard deviation.

### Drill 3.3

The delivery fee, in dollars, paid on 15 orders:

```
  5    4   27    3    6    4    9    2    5   12    4    7    3    8    6
```

(a) Find the mean, median, mode, Q1, Q3 and the standard deviation.
(b) Is the distribution skewed? In which direction? Which measure of the centre is better here?
(c) The order with the fee of 27 is removed. Recalculate the mean and the median.

### Drill 3.4

The time that customers stay in a shop is normally distributed with a mean of 120 minutes and a standard deviation of 15 minutes.

(a) Between which two values do about 68.27% of the customers stay?
(b) Between which two values do about 95.44% of the customers stay?
(c) A customer stays 165 minutes. How many standard deviations above the mean is this?

### Solutions — Topic 3

**3.1**

Sorted data (n = 9): 4, 7, 7, 8, 10, 12, 13, 15, 23.

| Measure | Working | Answer |
|---|---|---|
| Mean | Σx = 99. 99 / 9 | **11.00** |
| Median | position (n + 1)/2 = 5; the 5th value = 10 | **10** |
| Mode | 7 appears 2 times | **7** (unimodal) |
| Range | 23 − 4 | **19** |
| Midrange | (4 + 23)/2 | **13.5** |
| Q1 | position (n + 1)/4 = 2.5; position 2.5 → average of the 2nd and 3rd values = (7 + 7)/2 = 7 | **7** |
| Q3 | position 3(n + 1)/4 = 7.5; position 7.5 → average of the 7th and 8th values = (13 + 15)/2 = 14 | **14** |
| IQR | 14 − 7 | **7** |
| Variance | Σx² = 1345. Σ(x − x̄)² = 1345 − 99²/9 = 256. s² = 256 / 8 | **32.00** |
| Standard deviation | √32.00 | **5.66** |

**3.2**

Sorted data (n = 12): 18, 20, 20, 22, 24, 25, 27, 30, 30, 33, 36, 39.

| Measure | Working | Answer |
|---|---|---|
| Mean | Σx = 324. 324 / 12 | **27.00** |
| Median | position (n + 1)/2 = 6.5; position 6.5 → average of the 6th and 7th values = (25 + 27)/2 = 26 | **26** |
| Mode | 20 and 30 appear 2 times | **20 and 30** (bimodal) |
| Range | 39 − 18 | **21** |
| Midrange | (18 + 39)/2 | **28.5** |
| Q1 | position (n + 1)/4 = 3.25; position 3.25 → average of the 3rd and 4th values = (20 + 22)/2 = 21 | **21** |
| Q3 | position 3(n + 1)/4 = 9.75; position 9.75 → average of the 9th and 10th values = (30 + 33)/2 = 31.5 | **31.5** |
| IQR | 31.5 − 21 | **10.5** |
| Variance | Σx² = 9244. Σ(x − x̄)² = 9244 − 324²/12 = 496. s² = 496 / 11 | **45.09** |
| Standard deviation | √45.09 | **6.71** |

**3.3 (a)**

Sorted data (n = 15): 2, 3, 3, 4, 4, 4, 5, 5, 6, 6, 7, 8, 9, 12, 27.

| Measure | Working | Answer |
|---|---|---|
| Mean | Σx = 105. 105 / 15 | **7.00** |
| Median | position (n + 1)/2 = 8; the 8th value = 5 | **5** |
| Mode | 4 appears 3 times | **4** (unimodal) |
| Range | 27 − 2 | **25** |
| Midrange | (2 + 27)/2 | **14.5** |
| Q1 | position (n + 1)/4 = 4; the 4th value = 4 | **4** |
| Q3 | position 3(n + 1)/4 = 12; the 12th value = 8 | **8** |
| IQR | 8 − 4 | **4** |
| Variance | Σx² = 1259. Σ(x − x̄)² = 1259 − 105²/15 = 524. s² = 524 / 14 | **37.43** |
| Standard deviation | √37.43 | **6.12** |

**(b)** The mean (7.00) is larger than the median (5), so the data are **positively skewed** (skewed to the right). The value 27 pulls the mean up. The **median** is the better measure of the centre here, because it is not affected by the extreme value.
**(c)** Without 27: n = 14, Σx = 78, mean = 78/14 = **5.57**. Median = average of the 7th and 8th values = **5**. The mean falls a lot (7.00 → 5.57). The median hardly moves (5 → 5).

**3.4** (a) mean ± 1 SD = 120 ± 15 = **105 to 135 minutes**. (b) mean ± 2 SD = 120 ± 30 = **90 to 150 minutes**. (c) (165 − 120)/15 = **3 standard deviations** above the mean, which is very unusual.

---

## Topic 4 — Sampling arithmetic

### Method

- Systematic sampling: skip interval = N ÷ n. Pick a random start between 1 and the interval, then add the interval each time.
- Proportional stratified sampling and quota sampling: sample size of a group = total sample × the group's share of the population. The difference: in stratified sampling the people inside each group are chosen at random; in quota sampling they are not.

### Drill 4.1

A shop has a list of 12,000 members and wants a systematic sample of 400. (a) Find the skip interval. (b) The random start is 17. Which are the first four members chosen?

### Drill 4.2

A company has 5,000 customers in Hong Kong Island, 3,000 in Kowloon and 2,000 in the New Territories. It wants a proportional stratified sample of 500. How many customers come from each region?

### Drill 4.3

A population is 55% female and 45% male. A quota sample of 400 people must match these proportions. (a) How many women and how many men? (b) Why is this not a probability sample?

### Solutions — Topic 4

**4.1** (a) Skip interval = 12,000 ÷ 400 = **30**. (b) 17, 17 + 30 = 47, 77, 107 → members **17, 47, 77 and 107**.

**4.2** Total = 10,000. Hong Kong Island: 500 × 5,000/10,000 = **250**. Kowloon: 500 × 3,000/10,000 = **150**. New Territories: 500 × 2,000/10,000 = **100**. Check: 250 + 150 + 100 = 500.

**4.3** (a) Women: 400 × 0.55 = **220**. Men: 400 × 0.45 = **180**. (b) The interviewer chooses who fills the quota (usually whoever is convenient), so each person does not have a known chance of being selected. That gives selection bias.

---

## Topic 5 — t-tests

### Method

| Test | Use it when | t | df |
|---|---|---|---|
| One-sample | one sample is compared with a known standard value | t = (x̄ − μ) / (s/√n) | n − 1 |
| Independent-samples | two different groups are compared | t = (x̄₁ − x̄₂) / √(s₁²/n₁ + s₂²/n₂) | n₁ + n₂ − 2 |
| Paired-samples | the same subjects are measured twice | t = x̄d / (sd/√n) | n − 1 (n = number of pairs) |

Six lines for every answer: (1) the test and why, (2) H0 and H1, (3) formula and numbers, (4) df and critical value, (5) compare and decide, (6) a conclusion in the words of the question.

- "Is there a difference?" → two-tailed, H1 uses ≠. "Increased", "better", "more", "less" → one-tailed, H1 uses > or <.
- Reject H0 when the size of t is larger than the critical value (two-tailed), or when t is beyond the critical value in the direction of H1 (one-tailed).
- "Do not reject H0" does not prove that H0 is true. It means the evidence is not strong enough.

Critical values for these drills (α = 0.05):

| df | 7 | 15 | 20 | 24 | 29 | 40 |
|---|---|---|---|---|---|---|
| One-tailed | 1.895 | 1.753 | 1.725 | 1.711 | 1.699 | 1.684 |
| Two-tailed | 2.365 | 2.131 | 2.086 | 2.064 | 2.045 | 2.021 |

### Drill 5.1

A machine should fill bags with 50 g of tea. A sample of 16 bags has a mean of 52.5 g and a standard deviation of 4 g. At the 5% level, is the mean weight different from 50 g?

### Drill 5.2

A supplier says its batteries last 200 hours on average. A buyer thinks they last less. A sample of 25 batteries has a mean of 198 hours and a standard deviation of 8 hours. Test the buyer's claim at the 5% level.

### Drill 5.3

Shop A (12 randomly chosen days) has mean daily sales of 78 (thousand dollars) with a standard deviation of 6. Shop B (10 randomly chosen days) has a mean of 72 with a standard deviation of 5. At the 5% level, do the two shops have different mean daily sales?

### Drill 5.4

21 visitors see web page A and 21 other visitors see web page B. Time on the page: A mean 34.2 seconds, SD 3.5. B mean 33.1 seconds, SD 3.9. At the 5% level, is there a difference?

### Drill 5.5

Eight customers were counted for the number of times they opened a shopping app in the week before and the week after a new loyalty programme:

| Customer | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Before | 5 | 7 | 6 | 8 | 4 | 9 | 6 | 7 |
| After | 7 | 8 | 6 | 11 | 5 | 10 | 9 | 8 |

At the 5% level, did the programme increase app use? Calculate the differences, their mean and their standard deviation first.

### Drill 5.6

25 employees took a typing test before and after a course. The differences (after − before) have a mean of −0.6 words per minute and a standard deviation of 2.0. At the 5% level, did the course change the typing speed?

### Drill 5.7

Name the correct t-test for each study.

1. A bank compares the mean waiting time at one branch with the bank's target of 5 minutes.
2. A shop compares the spending of customers who received a coupon with the spending of other customers who did not.
3. A trainer measures the sales of the same 15 salespeople in the month before and the month after a workshop.
4. An app shows a red button to one random half of the users and a green button to the other half, and compares the mean number of clicks.
5. A factory checks whether the mean weight of its 500 g packs is really 500 g.
6. A clinic measures the blood pressure of each patient before and after a new diet.

### Drill 5.8

A company tests H0: "the new website does not change the mean order value". For each case, say whether the decision is correct, a Type I error or a Type II error.

1. In truth the website changes nothing. The test rejects H0.
2. In truth the website raises the order value. The test does not reject H0.
3. In truth the website raises the order value. The test rejects H0.
4. In truth the website changes nothing. The test does not reject H0.
5. The company lowers α from 0.05 to 0.01 and keeps the same sample size. What happens to the chance of each error?

### Solutions — Topic 5

**5.1**

1. Test: **one-sample t-test**, because one sample is compared with a standard value (50 g).
2. H0: μ = 50. H1: μ ≠ 50. This is two-tailed.
3. Formula: t = (x̄ − μ) / (s/√n)
   s/√n = 4/√16 = 1
   t = (52.5 − 50) / 1 = **2.50**
4. df = n − 1 = 15. Critical value (α = 0.05, two-tailed) = 2.131.
5. |t| = 2.50 > 2.131, so **reject H0**.
6. Conclusion: the mean weight is significantly different from 50 g. The machine overfills the bags.

**5.2**

1. Test: **one-sample t-test**, because one sample is compared with the claimed value (200 hours).
2. H0: μ = 200. H1: μ < 200. This is one-tailed (left).
3. Formula: t = (x̄ − μ) / (s/√n)
   s/√n = 8/√25 = 1.6
   t = (198 − 200) / 1.6 = **−1.25**
4. df = n − 1 = 24. Critical value (α = 0.05, one-tailed (left)) = −1.711.
5. t = −1.25 > −1.711, so **do not reject H0**.
6. Conclusion: there is not enough evidence that the batteries last less than 200 hours. The supplier's claim stands. (This does not prove the claim is true.)

**5.3**

1. Test: **independent-samples t-test**, because two different groups (two shops) are compared.
2. H0: μA = μB. H1: μA ≠ μB. This is two-tailed.
3. Formula: t = (x̄₁ − x̄₂) / √(s₁²/n₁ + s₂²/n₂)
   √(6²/12 + 5²/10) = √(3 + 2.5) = √5.5 = 2.3452
   t = (78 − 72) / 2.3452 = **2.56**
4. df = n₁ + n₂ − 2 = 12 + 10 − 2 = 20. Critical value (α = 0.05, two-tailed) = 2.086.
5. |t| = 2.56 > 2.086, so **reject H0**.
6. Conclusion: the mean daily sales of the two shops are significantly different. Shop A sells more.

**5.4**

1. Test: **independent-samples t-test**, because two different groups of visitors are compared.
2. H0: μA = μB. H1: μA ≠ μB. This is two-tailed.
3. Formula: t = (x̄₁ − x̄₂) / √(s₁²/n₁ + s₂²/n₂)
   √(3.5²/21 + 3.9²/21) = √(0.5833 + 0.7243) = √1.3076 = 1.1435
   t = (34.2 − 33.1) / 1.1435 = **0.96**
4. df = n₁ + n₂ − 2 = 21 + 21 − 2 = 40. Critical value (α = 0.05, two-tailed) = 2.021.
5. |t| = 0.96 < 2.021, so **do not reject H0**.
6. Conclusion: there is no significant difference in the time on the two pages. The 1.1-second gap can be sampling error.

**5.5**

| Customer | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | Σ |
|---|---|---|---|---|---|---|---|---|---|
| d = after − before | 2 | 1 | 0 | 3 | 1 | 1 | 3 | 1 | 12 |
| d² | 4 | 1 | 0 | 9 | 1 | 1 | 9 | 1 | 26 |

x̄d = 12/8 = 1.5. sd² = (Σd² − (Σd)²/n)/(n − 1) = (26 − 12²/8)/7 = 1.1429. sd = 1.069.

1. Test: **paired-samples t-test**, because the same eight customers are measured twice.
2. H0: μd = 0. H1: μd > 0. This is one-tailed (right).
3. Formula: t = x̄d / (sd/√n)
   sd/√n = 1.069/√8 = 0.378
   t = 1.5 / 0.378 = **3.97**
4. df = n − 1 = 7. Critical value (α = 0.05, one-tailed (right)) = 1.895.
5. t = 3.97 > 1.895, so **reject H0**.
6. Conclusion: the loyalty programme significantly increased the use of the app.

**5.6**

1. Test: **paired-samples t-test**, because the same 25 employees are measured twice.
2. H0: μd = 0. H1: μd ≠ 0. This is two-tailed.
3. Formula: t = x̄d / (sd/√n)
   sd/√n = 2.0/√25 = 0.4
   t = −0.6 / 0.4 = **−1.50**
4. df = n − 1 = 24. Critical value (α = 0.05, two-tailed) = 2.064.
5. |t| = 1.50 < 2.064, so **do not reject H0**.
6. Conclusion: there is no significant change in typing speed after the course.

**5.7** 1 one-sample (one branch against a target value) · 2 independent-samples (two different groups of customers) · 3 paired-samples (the same salespeople twice) · 4 independent-samples (two random groups; this is an A/B test) · 5 one-sample (against the standard 500 g) · 6 paired-samples (the same patients twice).

**5.8** 1 **Type I error** (a true H0 is rejected; a false alarm). 2 **Type II error** (a false H0 is not rejected; a miss). 3 Correct decision (this is what power measures). 4 Correct decision. 5 The chance of a Type I error falls (it equals α). The chance of a Type II error rises, so the power (1 − β) falls.

---

## Topic 6 — A/B test numbers

### Method

- Conversion rate = conversions ÷ visitors.
- Absolute uplift = rate of B − rate of A (in percentage points). Relative uplift = (rate of B − rate of A) ÷ rate of A.
- The result is statistically significant when the p-value is smaller than α.
- Then ask the second question: is the uplift large enough to matter (practical significance)?

### Drill 6.1

An online shop runs an A/B test for 30 days. Version A (the control): 8,000 visitors, 400 purchases. Version B (a new checkout button): 8,000 visitors, 460 purchases. The calculator reports a p-value of 0.03.

(a) Calculate the conversion rate of each version.
(b) Calculate the absolute uplift and the relative uplift of B.
(c) Is the result significant at α = 0.05? At α = 0.01?
(d) Before the test, the team set the baseline at 5% and the minimum detectable effect at 10% (relative). What conversion rate did they want to be able to detect?
(e) Give two things to check before the company makes B the standard.

### Solution 6.1

(a) A: 400/8,000 = **5.00%**. B: 460/8,000 = **5.75%**.
(b) Absolute uplift = 5.75% − 5.00% = **0.75 percentage points**. Relative uplift = 0.75 / 5.00 = **15.0%**.
(c) 0.03 < 0.05 → significant at the 5% level: reject H0 that the two versions convert the same. 0.03 > 0.01 → not significant at the 1% level.
(d) 5% × (1 ± 0.10) → the team wanted to detect a change to **4.5% or 5.5%**.
(e) Any two: practical significance (is +0.75 points worth the cost of the change?) · downstream metrics (do returns, average order value or lifetime value fall?) · was the sample large enough and the period normal (no holiday or sale)? · is the tracking correct (no bugs)? · one variable at a time can leave you at a local maximum.

---

## Topic 7 — Linear regression

### Method

1. Make a table with the columns x, y, x², xy. Add up each column.
2. Sxx = Σx² − (Σx)²/n. Sxy = Σxy − (Σx)(Σy)/n.
3. Slope b1 = Sxy / Sxx. Intercept b0 = ȳ − b1x̄.
4. Prediction: put the new x into ŷ = b0 + b1x. Residual = actual y − predicted ŷ.
5. Meaning of the slope: when x rises by one unit, y changes by b1 units on average.
6. For a forecast, x is the time period (1, 2, 3, …).

### Drill 7.1

Advertising spending (x, thousand dollars) and sales (y, ten thousand dollars) in six months:

| x | 2 | 3 | 5 | 6 | 8 | 9 |
|---|---|---|---|---|---|---|
| y | 4 | 5 | 7 | 10 | 11 | 14 |

(a) Find the least-squares line. (b) Predict the sales when the spending is 7. (c) Explain the slope in words.

### Drill 7.2

The sales of a new product (in hundreds of units) in its first five months were 20, 24, 23, 29, 34.

(a) Fit a trend line with x = the month number. (b) Forecast the sales in months 6 and 7. (c) Why should the company be careful with the month-7 forecast?

### Drill 7.3

A shop tries five prices (x, dollars) and records the weekly demand (y, units):

| x | 10 | 12 | 14 | 16 | 18 |
|---|---|---|---|---|---|
| y | 95 | 90 | 82 | 76 | 67 |

(a) Find the least-squares line. (b) Predict the demand at a price of 15. (c) Calculate the residual for the price of 12. (d) What does the sign of the slope tell you?

### Solutions — Topic 7

**7.1 (a)**

|  | x | y | x² | xy |
|---|---|---|---|---|
|  | 2 | 4 | 4 | 8 |
|  | 3 | 5 | 9 | 15 |
|  | 5 | 7 | 25 | 35 |
|  | 6 | 10 | 36 | 60 |
|  | 8 | 11 | 64 | 88 |
|  | 9 | 14 | 81 | 126 |
| **Σ** | **33** | **51** | **219** | **332** |

- n = 6, x̄ = 33/6 = 5.5, ȳ = 51/6 = 8.5
- Sxx = Σx² − (Σx)²/n = 219 − 33²/6 = 219 − 181.5 = **37.5**
- Sxy = Σxy − (Σx)(Σy)/n = 332 − (33)(51)/6 = 332 − 280.5 = **51.5**
- b1 = Sxy / Sxx = 51.5 / 37.5 = **1.3733**
- b0 = ȳ − b1x̄ = 8.5 − (1.3733)(5.5) = **0.9467**
- Line: **ŷ = 0.9467 + 1.3733x**
- x = 7: ŷ = 0.9467 + 1.3733 × 7 = **10.56** (ten thousand dollars)

(b) See the last line: ŷ = **10.56**, that is sales of about $105,600. (c) The slope is 1.37: each extra $1,000 of advertising goes with about $13,700 more sales on average.

**7.2 (a)**

|  | x | y | x² | xy |
|---|---|---|---|---|
|  | 1 | 20 | 1 | 20 |
|  | 2 | 24 | 4 | 48 |
|  | 3 | 23 | 9 | 69 |
|  | 4 | 29 | 16 | 116 |
|  | 5 | 34 | 25 | 170 |
| **Σ** | **15** | **130** | **55** | **423** |

- n = 5, x̄ = 15/5 = 3, ȳ = 130/5 = 26
- Sxx = Σx² − (Σx)²/n = 55 − 15²/5 = 55 − 45 = **10**
- Sxy = Σxy − (Σx)(Σy)/n = 423 − (15)(130)/5 = 423 − 390 = **33**
- b1 = Sxy / Sxx = 33 / 10 = **3.3**
- b0 = ȳ − b1x̄ = 26 − (3.3)(3) = **16.1**
- Line: **ŷ = 16.1 + 3.3x**
- x = 6: ŷ = 16.1 + 3.3 × 6 = **35.90** hundred units
- x = 7: ŷ = 16.1 + 3.3 × 7 = **39.20** hundred units

(c) Months 6 and 7 are outside the data (months 1 to 5), there are only five points, and the trend may not continue. The model has not been tested on new data.

**7.3 (a)**

|  | x | y | x² | xy |
|---|---|---|---|---|
|  | 10 | 95 | 100 | 950 |
|  | 12 | 90 | 144 | 1080 |
|  | 14 | 82 | 196 | 1148 |
|  | 16 | 76 | 256 | 1216 |
|  | 18 | 67 | 324 | 1206 |
| **Σ** | **70** | **410** | **1020** | **5600** |

- n = 5, x̄ = 70/5 = 14, ȳ = 410/5 = 82
- Sxx = Σx² − (Σx)²/n = 1020 − 70²/5 = 1020 − 980 = **40**
- Sxy = Σxy − (Σx)(Σy)/n = 5600 − (70)(410)/5 = 5600 − 5740 = **−140**
- b1 = Sxy / Sxx = −140 / 40 = **−3.5**
- b0 = ȳ − b1x̄ = 82 − (−3.5)(14) = **131**
- Line: **ŷ = 131 − 3.5x**
- x = 15: ŷ = 131 − 3.5 × 15 = **78.50** units
- x = 12: ŷ = 131 − 3.5 × 12 = **89.00** units (needed for the residual)

(c) Residual at x = 12: actual − predicted = 90 − 89.00 = **1.00**. (d) The slope is negative: each extra dollar of price goes with 3.5 fewer units of demand on average.

---

## Topic 8 — Logistic regression

### Method

1. z = b0 + b1x₁ + b2x₂ + …
2. P(Y = 1) = 1 / (1 + e^(−z)). On the calculator: change the sign of z, press eˣ, add 1, press 1/x.
3. Classify as class 1 when P ≥ 0.5 (the same as z ≥ 0).
4. Log-odds: ln(p / (1 − p)) = z. So P = 0.5 exactly when z = 0.
5. A positive coefficient raises the probability when its x rises. A negative coefficient lowers it.

Values worth knowing: z = −2 → 0.12 · z = −1 → 0.27 · z = 0 → 0.50 · z = 1 → 0.73 · z = 2 → 0.88.

### Drill 8.1

A model for "the customer buys the extended warranty" is z = −3 + 0.5x, where x is the price of the product in thousand dollars. Calculate the probability and the class for x = 4, 6, 8 and 10.

### Drill 8.2

A model for "the customer renews" is z = −6 + 0.1 × age + 1.5 × member, where member is 1 for members and 0 for others. Calculate the probability and the class for: (a) age 30, member. (b) age 45, member. (c) age 50, not a member. (d) age 60, member.

### Drill 8.3

A model is z = −2 + 0.4x. (a) At which x is the probability exactly 0.5? (b) What is the log-odds when the probability is 0.8? (c) At which x is the probability 0.8?

### Solutions — Topic 8

**8.1**

| x | z | P | P (2 d.p.) | Class |
|---|---|---|---|---|
| 4 | −3 + 0.5 × 4 = −1 | 1/(1 + e^(1)) = 0.269 | 0.27 | not buy |
| 6 | −3 + 0.5 × 6 = 0 | 1/(1 + e^(0)) = 0.500 | 0.50 | buy |
| 8 | −3 + 0.5 × 8 = 1 | 1/(1 + e^(−1)) = 0.731 | 0.73 | buy |
| 10 | −3 + 0.5 × 10 = 2 | 1/(1 + e^(−2)) = 0.881 | 0.88 | buy |

At x = 6 the probability is exactly 0.5, which is classified as class 1 with the rule P ≥ 0.5.

**8.2**

| Case | z | P | Class |
|---|---|---|---|
| (a) | −6 + 0.1 × 30 + 1.5 × 1 = −1.5 | 0.18 | not renew |
| (b) | −6 + 0.1 × 45 + 1.5 × 1 = 0 | 0.50 | renew |
| (c) | −6 + 0.1 × 50 + 1.5 × 0 = −1 | 0.27 | not renew |
| (d) | −6 + 0.1 × 60 + 1.5 × 1 = 1.5 | 0.82 | renew |

Being a member adds 1.5 to z, the same as 15 more years of age.

**8.3** (a) P = 0.5 when z = 0: −2 + 0.4x = 0 → x = **5**. (b) ln(0.8/0.2) = ln 4 = **1.386**. (c) −2 + 0.4x = 1.386 → x = (1.386 + 2)/0.4 = **8.47**.

---

## Topic 9 — Entropy and ID3 decision trees

### Method

1. Count the classes in the whole set. H(S) = −Σ pᵢ log₂ pᵢ.
2. For one attribute, make a table: each value, the IDs, the class counts, the entropy of that subset.
3. Weighted entropy = Σ (size of subset ÷ size of S) × entropy of subset.
4. Gain = H(S) − weighted entropy.
5. Do steps 2–4 for every attribute. The largest gain is the split.
6. Draw the node, one branch per value, with the IDs. A pure branch is a leaf. For an impure branch, repeat steps 1–5 with only its rows and the attributes not yet used.
7. Stop when all rows in a branch have the same class, or no attribute is left, or no row is left.

Entropy values to know: 1:1 → 1 · 1:2 → 0.918 · 1:3 → 0.811 · 1:4 → 0.722 · 1:5 → 0.650 · 2:3 → 0.971 · 3:5 → 0.954 · 5:7 → 0.980 · pure → 0.

Rounding: the solutions keep full precision inside the calculation and show 3 decimals. If you subtract the rounded values yourself, the third decimal can differ by 1 (0.548 against 0.549). To 2 decimals the answers agree, and that is what the exam asks for.

### Drill 9.1

Calculate the entropy of a node with these class counts: (a) 8 Yes, 8 No · (b) 6 Yes, 2 No · (c) 9 Yes, 1 No · (d) 7 Yes, 0 No · (e) 5 Yes, 3 No · (f) three classes with 4, 2 and 2 rows · (g) three classes with 3, 3 and 3 rows.

### Drill 9.2

A shop wants to predict whether a customer responds to a promotion.

| ID | Age | Member | Channel | Respond |
|---|---|---|---|---|
| 1 | Young | Yes | Email | Yes |
| 2 | Young | Yes | App | Yes |
| 3 | Young | No | SMS | No |
| 4 | Young | No | Email | No |
| 5 | Middle | Yes | SMS | Yes |
| 6 | Middle | Yes | Email | Yes |
| 7 | Middle | No | App | Yes |
| 8 | Middle | No | SMS | Yes |
| 9 | Senior | Yes | App | Yes |
| 10 | Senior | No | Email | No |
| 11 | Senior | No | SMS | No |
| 12 | Senior | Yes | SMS | No |

(a) Calculate the entropy of the data set. (b) Calculate the information gain of Age, Member and Channel. (c) Choose the root and draw the first split with the IDs. (d) Finish the tree. (e) Predict the class of: a Senior, a member, contacted by App; and a Young non-member contacted by SMS.

### Drill 9.3 (in the style of the 2025-26 final)

A bank wants to predict whether a loan is approved.

| ID | Income | Credit | Employed | Approve |
|---|---|---|---|---|
| 1 | High | Good | Yes | Yes |
| 2 | High | Bad | Yes | Yes |
| 3 | Medium | Good | Yes | Yes |
| 4 | Medium | Bad | No | No |
| 5 | Low | Good | Yes | Yes |
| 6 | Low | Bad | No | No |
| 7 | Low | Good | No | No |
| 8 | Medium | Good | No | Yes |

You are given: Gain(Income) = 0.27 and Gain(Credit) = 0.16.

(a) Calculate the information gain of Employed. Show the entropy of the data set and of each subset. (b) Which attribute is the root? Draw the first split with the instance IDs. Which branch must be split again? (c) The finished tree is 100% correct on the training data and 62% correct on new data. Name the problem and give two ways to reduce it.

### Drill 9.4 (continuous attribute)

Eight customers, sorted by age, with the class "buys the product":

| Age | 22 | 25 | 28 | 31 | 35 | 40 | 46 | 52 |
|---|---|---|---|---|---|---|---|---|
| Buys | No | No | Yes | Yes | Yes | No | No | No |

(a) Find the candidate thresholds for Age. (b) Calculate the information gain of each candidate. (c) Which threshold does the tree use?

### Solutions — Topic 9

**9.1**

- (a) counts (8, 8): −(8/16)log₂(8/16) − (8/16)log₂(8/16) = 1.000
- (b) counts (6, 2): −(6/8)log₂(6/8) − (2/8)log₂(2/8) = 0.811
- (c) counts (9, 1): −(9/10)log₂(9/10) − (1/10)log₂(1/10) = 0.469
- (d) counts (7, 0): 0 (pure) → **0**
- (e) counts (5, 3): −(5/8)log₂(5/8) − (3/8)log₂(3/8) = 0.954
- (f) counts (4, 2, 2): −(4/8)log₂(4/8) − (2/8)log₂(2/8) − (2/8)log₂(2/8) = 1.500
- (g) counts (3, 3, 3): −(3/9)log₂(3/9) − (3/9)log₂(3/9) − (3/9)log₂(3/9) = 1.585

A 50/50 node has the largest entropy for two classes (1). With three equal classes the largest entropy is log₂3 = 1.585.

**9.2 (a)** 7 Yes and 5 No. H(S) = −(7/12)log₂(7/12) − (5/12)log₂(5/12) = 0.980.

**(b)**

**Age**

| Value | IDs | Yes | No | Entropy |
|---|---|---|---|---|
| Young | 1, 2, 3, 4 | 2 | 2 | 1.000 |
| Middle | 5, 6, 7, 8 | 4 | 0 | 0.000 |
| Senior | 9, 10, 11, 12 | 1 | 3 | 0.811 |

Weighted entropy = (4/12)(1.000) + (4/12)(0.000) + (4/12)(0.811) = 0.604. **Gain(Age) = 0.980 − 0.604 = 0.376 ≈ 0.38**

**Member**

| Value | IDs | Yes | No | Entropy |
|---|---|---|---|---|
| Yes | 1, 2, 5, 6, 9, 12 | 5 | 1 | 0.650 |
| No | 3, 4, 7, 8, 10, 11 | 2 | 4 | 0.918 |

Weighted entropy = (6/12)(0.650) + (6/12)(0.918) = 0.784. **Gain(Member) = 0.980 − 0.784 = 0.196 ≈ 0.20**

**Channel**

| Value | IDs | Yes | No | Entropy |
|---|---|---|---|---|
| Email | 1, 4, 6, 10 | 2 | 2 | 1.000 |
| App | 2, 7, 9 | 3 | 0 | 0.000 |
| SMS | 3, 5, 8, 11, 12 | 2 | 3 | 0.971 |

Weighted entropy = (4/12)(1.000) + (3/12)(0.000) + (5/12)(0.971) = 0.738. **Gain(Channel) = 0.980 − 0.738 = 0.242 ≈ 0.24**

**(c)** The largest gain is Age (0.38), so **Age is the root**.

```
Age?
  Young: IDs 1, 2, 3, 4  →  2 Yes, 2 No  → split again
  Middle: IDs 5, 6, 7, 8  →  4 Yes, 0 No  → leaf Yes
  Senior: IDs 9, 10, 11, 12  →  1 Yes, 3 No  → split again
```

**(d)**

Branch Age = Young: IDs {1, 2, 3, 4}, counts (2 Yes, 2 No), entropy 1.000.

- Member: Yes {1, 2} → (2, 0) → 0.000; No {3, 4} → (0, 2) → 0.000. Weighted entropy 0.000. Gain = 1.000 − 0.000 = **1.000**
- Channel: Email {1, 4} → (1, 1) → 1.000; App {2} → (1, 0) → 0.000; SMS {3} → (0, 1) → 0.000. Weighted entropy 0.500. Gain = 1.000 − 0.500 = **0.500**

Largest gain → split this branch on **Member**.

Branch Age = Senior: IDs {9, 10, 11, 12}, counts (1 Yes, 3 No), entropy 0.811.

- Member: Yes {9, 12} → (1, 1) → 1.000; No {10, 11} → (0, 2) → 0.000. Weighted entropy 0.500. Gain = 0.811 − 0.500 = **0.311**
- Channel: App {9} → (1, 0) → 0.000; Email {10} → (0, 1) → 0.000; SMS {11, 12} → (0, 2) → 0.000. Weighted entropy 0.000. Gain = 0.811 − 0.000 = **0.811**

Largest gain → split this branch on **Channel**.

Final tree:

```
Age?
├─ Young → Member?
│  ├─ Yes → Yes
│  └─ No → No
├─ Middle → Yes
└─ Senior → Channel?
   ├─ App → Yes
   ├─ Email → No
   └─ SMS → No
```

**(e)** Senior, member, App → follow Age = Senior, then Channel = App → **Yes**. Young, non-member, SMS → follow Age = Young, then Member = No → **No**.

**9.3 (a)** 5 Yes and 3 No. H(S) = −(5/8)log₂(5/8) − (3/8)log₂(3/8) = 0.954.

| Employed | IDs | Yes | No | Entropy |
|---|---|---|---|---|
| Yes | 1, 2, 3, 5 | 4 | 0 | 0.000 |
| No | 4, 6, 7, 8 | 1 | 3 | 0.811 |

Weighted entropy = (4/8)(0.000) + (4/8)(0.811) = 0.406. **Gain(Employed) = 0.954 − 0.406 = 0.549 ≈ 0.55**.

**(b)** Employed has the largest gain (0.55 > 0.27 > 0.16), so **Employed is the root**.

```
Employed?
  Yes: IDs 1, 2, 3, 5  →  4 Yes, 0 No  → leaf Yes
  No: IDs 4, 6, 7, 8  →  1 Yes, 3 No  → split again
```

The branch Employed = No is not pure, so it must be split again with Income or Credit.

**(c)** The tree is **overfitting**: it has learned the training data too well, including noise, so it does not generalise to new data. Fix 1, **pre-pruning**: stop growing early (a maximum depth, or a minimum number of instances in a node). Fix 2, **post-pruning**: grow the full tree, then replace a subtree by a leaf when the accuracy does not get worse (subtree replacement), or use subtree raising.

**9.4 (a)** The class changes between 25 and 28, and between 35 and 40. Candidate thresholds = the midpoints: **26.5 and 37.5**.

**(b)** Whole set: 3 Yes, 5 No. H(S) = −(3/8)log₂(3/8) − (5/8)log₂(5/8) = 0.954.

- Age ≤ 26.5: (0 Yes, 2 No) → 0.000. Age > 26.5: (3 Yes, 3 No) → 1.000. Weighted = (2/8)(0.000) + (6/8)(1.000) = 0.750. Gain = 0.954 − 0.750 = **0.204**
- Age ≤ 37.5: (3 Yes, 2 No) → 0.971. Age > 37.5: (0 Yes, 3 No) → 0.000. Weighted = (5/8)(0.971) + (3/8)(0.000) = 0.607. Gain = 0.954 − 0.607 = **0.348**

**(c)** The larger gain is at **Age ≤ 37.5** (gain 0.35). The tree tests "Age ≤ 37.5?".

---

## Topic 10 — K-means clustering

### Method

1. Start with K centroids (given, or K of the points).
2. Assign: for every point, calculate the distance to every centroid, d = √((x − cx)² + (y − cy)²). Put the point in the cluster of the nearest centroid.
3. Update: new centroid = the mean of the points in the cluster (mean of the x values, mean of the y values).
4. Repeat steps 2 and 3. Stop when no point changes cluster.
5. SSE = the sum, over all points, of the squared distance to the point's own centroid. Smaller is tighter.
6. Elbow method: plot SSE against K and choose the K at the bend, where adding one more cluster stops giving a large drop.

In the exam, draw one table per iteration: point, distance to each centroid, cluster. In one dimension the distance is just |x − c|.

### Drill 10.1 (one dimension)

The number of purchases of six customers: a = 2, b = 4, c = 5, d = 10, e = 12, f = 20. Use k-means with K = 2. The initial centroids are c1 = 2 and c2 = 5. Run the algorithm until it converges and give the final clusters and centroids.

### Drill 10.2

Seven customers (x = visits, y = spending):

| Point | P1 | P2 | P3 | P4 | P5 | P6 | P7 |
|---|---|---|---|---|---|---|---|
| x | 1 | 2 | 2 | 6 | 7 | 8 | 5 |
| y | 2 | 2 | 4 | 5 | 7 | 6 | 4 |

K = 2. Initial centroids: c1 = P1 (1, 2) and c2 = P2 (2, 2). Run k-means until it converges. Give the clusters, the centroids and the SSE of the final clustering.

### Drill 10.3

Eight points:

| Point | A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|---|
| x | 1 | 2 | 1 | 6 | 7 | 8 | 4 | 5 |
| y | 1 | 2 | 3 | 6 | 8 | 6 | 10 | 11 |

K = 3. Initial centroids: c1 = A (1, 1), c2 = D (6, 6), c3 = G (4, 10). (a) Do the first iteration: distances, clusters, new centroids. (b) Do the second iteration. Has the algorithm converged? (c) Calculate the SSE of the final clustering.

### Drill 10.4 (elbow method)

K-means was run for K = 1 to 6. The SSE values were: K = 1: 120, K = 2: 48, K = 3: 20, K = 4: 16, K = 5: 13, K = 6: 11. (a) How much does the SSE fall at each step? (b) Which K does the elbow method choose and why? (c) Why not choose the K with the smallest SSE?

### Solutions — Topic 10

**10.1**

Iteration 1. Centroids: c1 = 2, c2 = 5.

| Point | Distance to c1 | Distance to c2 | Cluster |
|---|---|---|---|
| a 2 | 0.00 | 3.00 | 1 |
| b 4 | 2.00 | 1.00 | 2 |
| c 5 | 3.00 | 0.00 | 2 |
| d 10 | 8.00 | 5.00 | 2 |
| e 12 | 10.00 | 7.00 | 2 |
| f 20 | 18.00 | 15.00 | 2 |

Clusters: cluster 1 = {a} · cluster 2 = {b, c, d, e, f}.
New centroids: c1 = 2 · c2 = 10.2.

Iteration 2. Centroids: c1 = 2, c2 = 10.2.

| Point | Distance to c1 | Distance to c2 | Cluster |
|---|---|---|---|
| a 2 | 0.00 | 8.20 | 1 |
| b 4 | 2.00 | 6.20 | 1 |
| c 5 | 3.00 | 5.20 | 1 |
| d 10 | 8.00 | 0.20 | 2 |
| e 12 | 10.00 | 1.80 | 2 |
| f 20 | 18.00 | 9.80 | 2 |

Clusters: cluster 1 = {a, b, c} · cluster 2 = {d, e, f}.
New centroids: c1 = 3.67 · c2 = 14.

Iteration 3. Centroids: c1 = 3.67, c2 = 14.

| Point | Distance to c1 | Distance to c2 | Cluster |
|---|---|---|---|
| a 2 | 1.67 | 12.00 | 1 |
| b 4 | 0.33 | 10.00 | 1 |
| c 5 | 1.33 | 9.00 | 1 |
| d 10 | 6.33 | 4.00 | 2 |
| e 12 | 8.33 | 2.00 | 2 |
| f 20 | 16.33 | 6.00 | 2 |

Clusters: cluster 1 = {a, b, c} · cluster 2 = {d, e, f}.
New centroids: c1 = 3.67 · c2 = 14.

The clusters did not change in iteration 3, so the algorithm has converged. **Final clusters: {a, b, c} with centroid 3.67, and {d, e, f} with centroid 14.** (Light buyers and heavy buyers.)

**10.2**

Iteration 1. Centroids: c1 = (1, 2), c2 = (2, 2).

| Point | Distance to c1 | Distance to c2 | Cluster |
|---|---|---|---|
| P1 (1, 2) | 0.00 | 1.00 | 1 |
| P2 (2, 2) | 1.00 | 0.00 | 2 |
| P3 (2, 4) | 2.24 | 2.00 | 2 |
| P4 (6, 5) | 5.83 | 5.00 | 2 |
| P5 (7, 7) | 7.81 | 7.07 | 2 |
| P6 (8, 6) | 8.06 | 7.21 | 2 |
| P7 (5, 4) | 4.47 | 3.61 | 2 |

Clusters: cluster 1 = {P1} · cluster 2 = {P2, P3, P4, P5, P6, P7}.
New centroids: c1 = (1, 2) · c2 = (5, 4.67).

Iteration 2. Centroids: c1 = (1, 2), c2 = (5, 4.67).

| Point | Distance to c1 | Distance to c2 | Cluster |
|---|---|---|---|
| P1 (1, 2) | 0.00 | 4.81 | 1 |
| P2 (2, 2) | 1.00 | 4.01 | 1 |
| P3 (2, 4) | 2.24 | 3.07 | 1 |
| P4 (6, 5) | 5.83 | 1.05 | 2 |
| P5 (7, 7) | 7.81 | 3.07 | 2 |
| P6 (8, 6) | 8.06 | 3.28 | 2 |
| P7 (5, 4) | 4.47 | 0.67 | 2 |

Clusters: cluster 1 = {P1, P2, P3} · cluster 2 = {P4, P5, P6, P7}.
New centroids: c1 = (1.67, 2.67) · c2 = (6.5, 5.5).

Iteration 3. Centroids: c1 = (1.67, 2.67), c2 = (6.5, 5.5).

| Point | Distance to c1 | Distance to c2 | Cluster |
|---|---|---|---|
| P1 (1, 2) | 0.94 | 6.52 | 1 |
| P2 (2, 2) | 0.75 | 5.70 | 1 |
| P3 (2, 4) | 1.37 | 4.74 | 1 |
| P4 (6, 5) | 4.92 | 0.71 | 2 |
| P5 (7, 7) | 6.87 | 1.58 | 2 |
| P6 (8, 6) | 7.16 | 1.58 | 2 |
| P7 (5, 4) | 3.59 | 2.12 | 2 |

Clusters: cluster 1 = {P1, P2, P3} · cluster 2 = {P4, P5, P6, P7}.
New centroids: c1 = (1.67, 2.67) · c2 = (6.5, 5.5).

The clusters did not change in iteration 3, so the algorithm has converged. **SSE = 13.33** (add the squared distances of the last table).

**10.3**

Iteration 1. Centroids: c1 = (1, 1), c2 = (6, 6), c3 = (4, 10).

| Point | Distance to c1 | Distance to c2 | Distance to c3 | Cluster |
|---|---|---|---|---|
| A (1, 1) | 0.00 | 7.07 | 9.49 | 1 |
| B (2, 2) | 1.41 | 5.66 | 8.25 | 1 |
| C (1, 3) | 2.00 | 5.83 | 7.62 | 1 |
| D (6, 6) | 7.07 | 0.00 | 4.47 | 2 |
| E (7, 8) | 9.22 | 2.24 | 3.61 | 2 |
| F (8, 6) | 8.60 | 2.00 | 5.66 | 2 |
| G (4, 10) | 9.49 | 4.47 | 0.00 | 3 |
| H (5, 11) | 10.77 | 5.10 | 1.41 | 3 |

Clusters: cluster 1 = {A, B, C} · cluster 2 = {D, E, F} · cluster 3 = {G, H}.
New centroids: c1 = (1.33, 2) · c2 = (7, 6.67) · c3 = (4.5, 10.5).

Iteration 2. Centroids: c1 = (1.33, 2), c2 = (7, 6.67), c3 = (4.5, 10.5).

| Point | Distance to c1 | Distance to c2 | Distance to c3 | Cluster |
|---|---|---|---|---|
| A (1, 1) | 1.05 | 8.25 | 10.12 | 1 |
| B (2, 2) | 0.67 | 6.84 | 8.86 | 1 |
| C (1, 3) | 1.05 | 7.03 | 8.28 | 1 |
| D (6, 6) | 6.15 | 1.20 | 4.74 | 2 |
| E (7, 8) | 8.25 | 1.33 | 3.54 | 2 |
| F (8, 6) | 7.77 | 1.20 | 5.70 | 2 |
| G (4, 10) | 8.43 | 4.48 | 0.71 | 3 |
| H (5, 11) | 9.72 | 4.77 | 0.71 | 3 |

Clusters: cluster 1 = {A, B, C} · cluster 2 = {D, E, F} · cluster 3 = {G, H}.
New centroids: c1 = (1.33, 2) · c2 = (7, 6.67) · c3 = (4.5, 10.5).

(b) The clusters in iteration 2 are the same as in iteration 1, so the algorithm has converged after 2 iterations. (c) **SSE = 8.33**.

**10.4** (a) The falls are 72 (K = 1 → 2), 28 (K = 2 → 3), 4 (K = 3 → 4), 3 (K = 4 → 5), 2 (K = 5 → 6). (b) **K = 3**. The SSE falls a lot up to K = 3 and only a little after that, so the bend (the elbow) of the curve is at K = 3. (c) The SSE always falls when K rises, and it reaches 0 when every point is its own cluster. The smallest SSE gives too many clusters that mean nothing for the business.

---

## Topic 11 — Apriori and association rules

### Method

1. Minimum count = minimum support × number of transactions (round up).
2. C1: count every item. L1 = the items that reach the minimum count.
3. C2: join L1 with itself (all pairs of frequent items). Count. L2 = the frequent pairs.
4. C3: join two itemsets of L2 that share the first item. **Prune** the candidate if any of its 2-item subsets is not in L2 (Apriori principle). Count the rest. L3 = the frequent ones.
5. Continue until no candidate is left.
6. Rules: for every frequent itemset with 2 or more items, write every rule X → Y. Confidence = count(X and Y) ÷ count(X). Keep the rules that reach the minimum confidence. A k-itemset gives 2^k − 2 rules.
7. Support of a rule = count(X and Y) ÷ number of transactions. All rules from one itemset have the same support.

### Drill 11.1

A grocery shop has five transactions. Minimum support = 60%. Minimum confidence = 80%.

| TID | Items |
|---|---|
| T1 | Bread, Milk, Butter |
| T2 | Bread, Butter |
| T3 | Milk, Eggs |
| T4 | Bread, Milk, Butter, Jam |
| T5 | Bread, Eggs, Butter |

(a) Find all frequent itemsets with Apriori. (b) Generate the rules and say which pass. (c) Give one business suggestion.

### Drill 11.2

A phone shop has eight transactions. Minimum support = 37.5%. Minimum confidence = 75%.

| TID | Items |
|---|---|
| T1 | Phone, Case, Screen protector |
| T2 | Phone, Case, Screen protector, Earbuds |
| T3 | Phone, Case, Charger |
| T4 | Case, Screen protector, Earbuds |
| T5 | Phone, Screen protector, Earbuds |
| T6 | Phone, Case, Screen protector, Charger |
| T7 | Earbuds, Watch |
| T8 | Phone, Case, Earbuds |

(a) Find all frequent itemsets (show C1, L1, C2, L2, C3, L3). (b) Generate the rules from the frequent 2-itemsets and 3-itemsets and say which pass. (c) Give the support of the rule {Phone, Screen protector} → {Case}.

### Drill 11.3

Six transactions. Minimum support = 33% (a count of 2). Minimum confidence = 60%.

| TID | Items |
|---|---|
| T1 | A, B |
| T2 | A, C |
| T3 | A, B, D |
| T4 | A, C, D |
| T5 | B, D |
| T6 | A, D |

(a) Find L1 and L2. (b) Generate C3 with the join step and apply the prune step. Which candidates are removed before counting, and why? (c) Is any 3-itemset frequent? (d) Which rules from L2 pass?

### Drill 11.4 (quick counts)

A shop has 500 transactions. Tea is in 200, biscuits are in 150, and both are in 120.

(a) Support of {tea, biscuits}. (b) Confidence of tea → biscuits. (c) Confidence of biscuits → tea. (d) With minimum support 20% and minimum confidence 70%, which rule passes? (e) How many rules can be generated from one frequent 4-itemset?

### Solutions — Topic 11

**11.1 (a)** Minimum count = 60% × 5 = 3.

**C1 and L1**

| Itemset | Transactions | Count | Frequent? |
|---|---|---|---|
| {Bread} | T1, T2, T4, T5 | 4 | Yes |
| {Milk} | T1, T3, T4 | 3 | Yes |
| {Eggs} | T3, T5 | 2 | No |
| {Butter} | T1, T2, T4, T5 | 4 | Yes |
| {Jam} | T4 | 1 | No |

L1 = {Bread}, {Milk}, {Butter}.

**C2 and L2**

| Itemset | Transactions | Count | Frequent? |
|---|---|---|---|
| {Bread, Milk} | T1, T4 | 2 | No |
| {Bread, Butter} | T1, T2, T4, T5 | 4 | Yes |
| {Milk, Butter} | T1, T4 | 2 | No |

L2 = {Bread, Butter}.

C3 is empty, so the algorithm stops.

**(b)**

| Rule | Confidence | Passes? |
|---|---|---|
| {Bread} → {Butter} | 4/4 = 100% | Yes |
| {Butter} → {Bread} | 4/4 = 100% | Yes |

**(c)** Bread and butter are always bought together (both rules are 100%). Put them next to each other, or sell a bread-and-butter set, and recommend one when the customer picks the other.

**11.2 (a)** Minimum count = 37.5% × 8 = 3.

**C1 and L1**

| Itemset | Transactions | Count | Frequent? |
|---|---|---|---|
| {Phone} | T1, T2, T3, T5, T6, T8 | 6 | Yes |
| {Case} | T1, T2, T3, T4, T6, T8 | 6 | Yes |
| {Screen protector} | T1, T2, T4, T5, T6 | 5 | Yes |
| {Earbuds} | T2, T4, T5, T7, T8 | 5 | Yes |
| {Charger} | T3, T6 | 2 | No |
| {Watch} | T7 | 1 | No |

L1 = {Phone}, {Case}, {Screen protector}, {Earbuds}.

**C2 and L2**

| Itemset | Transactions | Count | Frequent? |
|---|---|---|---|
| {Phone, Case} | T1, T2, T3, T6, T8 | 5 | Yes |
| {Phone, Screen protector} | T1, T2, T5, T6 | 4 | Yes |
| {Phone, Earbuds} | T2, T5, T8 | 3 | Yes |
| {Case, Screen protector} | T1, T2, T4, T6 | 4 | Yes |
| {Case, Earbuds} | T2, T4, T8 | 3 | Yes |
| {Screen protector, Earbuds} | T2, T4, T5 | 3 | Yes |

L2 = {Phone, Case}, {Phone, Screen protector}, {Phone, Earbuds}, {Case, Screen protector}, {Case, Earbuds}, {Screen protector, Earbuds}.

**C3 and L3**

| Itemset | Transactions | Count | Frequent? |
|---|---|---|---|
| {Phone, Case, Screen protector} | T1, T2, T6 | 3 | Yes |
| {Phone, Case, Earbuds} | T2, T8 | 2 | No |
| {Phone, Screen protector, Earbuds} | T2, T5 | 2 | No |
| {Case, Screen protector, Earbuds} | T2, T4 | 2 | No |

L3 = {Phone, Case, Screen protector}.

C4 is empty, so the algorithm stops.

**(b)**

| Rule | Confidence | Passes? |
|---|---|---|
| {Phone} → {Case} | 5/6 = 83% | Yes |
| {Case} → {Phone} | 5/6 = 83% | Yes |
| {Phone} → {Screen protector} | 4/6 = 67% | No |
| {Screen protector} → {Phone} | 4/5 = 80% | Yes |
| {Phone} → {Earbuds} | 3/6 = 50% | No |
| {Earbuds} → {Phone} | 3/5 = 60% | No |
| {Case} → {Screen protector} | 4/6 = 67% | No |
| {Screen protector} → {Case} | 4/5 = 80% | Yes |
| {Case} → {Earbuds} | 3/6 = 50% | No |
| {Earbuds} → {Case} | 3/5 = 60% | No |
| {Screen protector} → {Earbuds} | 3/5 = 60% | No |
| {Earbuds} → {Screen protector} | 3/5 = 60% | No |
| {Phone, Case} → {Screen protector} | 3/5 = 60% | No |
| {Phone, Screen protector} → {Case} | 3/4 = 75% | Yes |
| {Case, Screen protector} → {Phone} | 3/4 = 75% | Yes |
| {Phone} → {Case, Screen protector} | 3/6 = 50% | No |
| {Case} → {Phone, Screen protector} | 3/6 = 50% | No |
| {Screen protector} → {Phone, Case} | 3/5 = 60% | No |

**(c)** Support = count of {Phone, Case, Screen protector} ÷ 8 = 3/8 = **37.5%**.

**11.3 (a)**

**C1 and L1**

| Itemset | Transactions | Count | Frequent? |
|---|---|---|---|
| {A} | T1, T2, T3, T4, T6 | 5 | Yes |
| {B} | T1, T3, T5 | 3 | Yes |
| {C} | T2, T4 | 2 | Yes |
| {D} | T3, T4, T5, T6 | 4 | Yes |

L1 = {A}, {B}, {C}, {D}.

**C2 and L2**

| Itemset | Transactions | Count | Frequent? |
|---|---|---|---|
| {A, B} | T1, T3 | 2 | Yes |
| {A, C} | T2, T4 | 2 | Yes |
| {A, D} | T3, T4, T6 | 3 | Yes |
| {B, C} | none | 0 | No |
| {B, D} | T3, T5 | 2 | Yes |
| {C, D} | T4 | 1 | No |

L2 = {A, B}, {A, C}, {A, D}, {B, D}.

Join step for C3: {A, B, C} is pruned because its subset {B, C} is not frequent; {A, C, D} is pruned because its subset {C, D} is not frequent.

**C3 and L3**

| Itemset | Transactions | Count | Frequent? |
|---|---|---|---|
| {A, B, D} | T3 | 1 | No |

L3 = empty.

C4 is empty, so the algorithm stops.

**(b) and (c)** The join step makes three candidates. Two are pruned before counting because one of their subsets is not frequent (see the join line above). The remaining candidate is counted, and it does not reach the minimum count. **No 3-itemset is frequent.**

**(d)**

| Rule | Confidence | Passes? |
|---|---|---|
| {A} → {B} | 2/5 = 40% | No |
| {B} → {A} | 2/3 = 67% | Yes |
| {A} → {C} | 2/5 = 40% | No |
| {C} → {A} | 2/2 = 100% | Yes |
| {A} → {D} | 3/5 = 60% | Yes |
| {D} → {A} | 3/4 = 75% | Yes |
| {B} → {D} | 2/3 = 67% | Yes |
| {D} → {B} | 2/4 = 50% | No |

**11.4** (a) 120/500 = **24%**. (b) 120/200 = **60%**. (c) 120/150 = **80%**. (d) Both rules have support 24% ≥ 20%. Only **biscuits → tea** (80%) reaches 70% confidence; tea → biscuits (60%) fails. (e) 2⁴ − 2 = **14** rules.

---

## Topic 12 — Collaborative filtering

### Method

**User-based** (find similar users):

1. Pearson similarity between the target user a and another user b, over the items both have rated: subtract each user's mean (over those items) from the ratings, multiply the deviations pair by pair and add them, then divide by √(Σ deviations of a squared) × √(Σ deviations of b squared).
2. Choose the nearest neighbours (the highest positive similarities).
3. Prediction = the target user's mean + Σ sim × (the neighbour's rating of the item − the neighbour's mean over all his ratings) ÷ Σ sim.

**Item-based** (find similar items):

1. Adjusted cosine between items i and j, over the users who rated both: subtract each **user's** mean from the ratings, then use the same fraction as above.
2. Prediction = Σ sim(i, p) × the target user's rating of item i ÷ Σ sim(i, p), over the most similar items the user has rated.

A similarity is always between −1 and 1. A negative value means opposite taste; leave that neighbour out.

### Drill 12.1 (user-based)

Five users rated five films from 1 to 5. Eva has not seen Film 5.

|  | Film 1 | Film 2 | Film 3 | Film 4 | Film 5 |
|---|---|---|---|---|---|
| Eva | 4 | 2 | 5 | 3 | ? |
| Finn | 5 | 1 | 4 | 2 | 5 |
| Gia | 2 | 5 | 1 | 4 | 1 |
| Hugo | 4 | 3 | 5 | 3 | 4 |
| Ivy | 3 | 3 | 4 | 2 | 3 |

(a) Calculate the Pearson similarity between Eva and each other user. (b) Predict Eva's rating of Film 5 from her two nearest neighbours. (c) Should Film 5 be recommended to Eva?

### Drill 12.2 (item-based)

Five users rated four products from 1 to 5. Kai has not rated product D.

|  | A | B | C | D |
|---|---|---|---|---|
| Kai | 5 | 2 | 4 | ? |
| Lia | 4 | 1 | 3 | 5 |
| Mo | 2 | 5 | 2 | 1 |
| Nia | 5 | 3 | 4 | 4 |
| Omar | 3 | 4 | 2 | 2 |

(a) Calculate the adjusted cosine similarity between product D and each of the products A, B and C. (b) Predict Kai's rating of D from the two most similar products. (c) Why does Amazon prefer item-based to user-based collaborative filtering?

### Drill 12.3 (plain cosine)

Two items were rated by the same three users. Item X: 5, 3, 4. Item Y: 4, 2, 5. Calculate the cosine similarity of the two rating vectors.

### Solutions — Topic 12

**12.1 (a)**

- **Finn**: over Films 1–4, Eva's mean = 3.5, deviations (0.5, −1.5, 1.5, −0.5). Finn's mean = 3, deviations (2, −2, 1, −1). Numerator = 6. Denominator = 2.236 × 3.162 = 7.071. **sim = 0.85**
- **Gia**: over Films 1–4, Eva's mean = 3.5, deviations (0.5, −1.5, 1.5, −0.5). Gia's mean = 3, deviations (−1, 2, −2, 1). Numerator = −7. Denominator = 2.236 × 3.162 = 7.071. **sim = −0.99**
- **Hugo**: over Films 1–4, Eva's mean = 3.5, deviations (0.5, −1.5, 1.5, −0.5). Hugo's mean = 3.75, deviations (0.25, −0.75, 1.25, −0.75). Numerator = 3.5. Denominator = 2.236 × 1.658 = 3.708. **sim = 0.94**
- **Ivy**: over Films 1–4, Eva's mean = 3.5, deviations (0.5, −1.5, 1.5, −0.5). Ivy's mean = 3, deviations (0, 0, 1, −1). Numerator = 2. Denominator = 2.236 × 1.414 = 3.162. **sim = 0.63**

**(b)** The two nearest neighbours are Hugo (0.94) and Finn (0.85). Eva's mean = 3.5. Hugo's mean over all five films = 3.8. Finn's mean over all five films = 3.4.

pred = 3.5 + [0.944 × (4 − 3.8) + 0.849 × (5 − 3.4)] / (0.944 + 0.849)
= 3.5 + 1.546 / 1.792 = 3.5 + 0.863 = **4.36**

**(c)** Yes. The predicted rating (4.36) is above Eva's own average (3.5), so she is likely to enjoy Film 5.

**12.2 (a)** User means over all their ratings: Lia 3.25, Mo 2.5, Nia 4, Omar 2.75. Kai is left out of the similarities because he has not rated D.

- **A and D**: deviations of A = (0.75, −0.5, 1, 0.25), deviations of D = (1.75, −1.5, 0, −0.75) (users Lia, Mo, Nia, Omar). Numerator = 1.875. Denominator = 1.369 × 2.424 = 3.319. **sim = 0.56**
- **B and D**: deviations of B = (−2.25, 2.5, −1, 1.25), deviations of D = (1.75, −1.5, 0, −0.75) (users Lia, Mo, Nia, Omar). Numerator = −8.625. Denominator = 3.725 × 2.424 = 9.029. **sim = −0.96**
- **C and D**: deviations of C = (−0.25, −0.5, 0, −0.75), deviations of D = (1.75, −1.5, 0, −0.75) (users Lia, Mo, Nia, Omar). Numerator = 0.875. Denominator = 0.935 × 2.424 = 2.267. **sim = 0.39**

**(b)** The two most similar products are A (0.56) and C (0.39). Kai rated them 5 and 4.

pred = (0.565 × 5 + 0.386 × 4) / (0.565 + 0.386) = 4.368 / 0.951 = **4.59**

**(c)** Item–item similarities are more stable than user–user similarities, so they can be computed in advance (offline). That makes the system fast and scalable for millions of users.

**12.3** cos = (X · Y) / (|X| × |Y|) = (5×4 + 3×2 + 4×5) / (√(25 + 9 + 16) × √(16 + 4 + 25)) = 46 / (7.071 × 6.708) = 46 / 47.434 = **0.97**. Plain cosine does not remove the users' different rating habits. Adjusted cosine does, by subtracting each user's mean.

---

## Topic 13 — Customer segment profit

### Method

1. Profit per customer = revenue per customer − cost to serve per customer.
2. Segment profit = number of customers × profit per customer. Add the segments for the total.
3. Share of profit = segment profit ÷ total profit. Share of customers = segment customers ÷ total customers.
4. Top 20% of customers: rank the segments by profit **per customer**. Count down until you have 20% of all customers. If the limit falls inside a segment, take only the customers you still need.
5. Compare with Pareto (20% of customers → 80% of profits) and advise: tiered servicing for the top, low-cost service for the rest, migration or de-marketing for loss-making customers.

### Drill 13.1

A bank has four customer segments.

| Segment | Customers | Annual revenue per customer ($) | Annual cost to serve per customer ($) |
|---|---|---|---|
| Private | 2,000 | 30,000 | 6,000 |
| Premier | 18,000 | 9,000 | 2,500 |
| Standard | 50,000 | 2,400 | 1,400 |
| Basic | 30,000 | 600 | 550 |

(a) Calculate the profit of each segment and the total. (b) What share of the profit comes from the top 20% of customers? (c) Does the bank follow the Pareto principle? (d) Is the value skew steep or shallow, and what should the bank do?

### Drill 13.2

An online grocery shop has five customer segments.

| Segment | Customers | Annual revenue per customer ($) | Annual cost to serve per customer ($) |
|---|---|---|---|
| Gold | 6,000 | 12,000 | 3,000 |
| Regular | 24,000 | 5,000 | 1,800 |
| Occasional | 30,000 | 1,500 | 900 |
| Coupon-only | 14,000 | 700 | 760 |
| Lapsed | 6,000 | 100 | 150 |

(a) Calculate the profit of each segment and the total. (b) What share of the profit comes from the top 20% of customers? (c) Which segments destroy value, and how much? (d) Recommend one action for the Gold segment and one for the Coupon-only segment.

### Solutions — Topic 13

**13.1 (a)**

| Segment | Customers | Profit per customer | Segment profit | Share of customers | Share of profit |
|---|---|---|---|---|---|
| Private | 2,000 | 30,000 − 6,000 = 24,000 | 48,000,000 | 2.0% | 22.2% |
| Premier | 18,000 | 9,000 − 2,500 = 6,500 | 117,000,000 | 18.0% | 54.0% |
| Standard | 50,000 | 2,400 − 1,400 = 1,000 | 50,000,000 | 50.0% | 23.1% |
| Basic | 30,000 | 600 − 550 = 50 | 1,500,000 | 30.0% | 0.7% |
| **Total** | **100,000** |  | **216,500,000** | 100% | 100% |

**(b)** 20% of 100,000 = 20,000 customers. Ranked by profit per customer: 2,000 Private (all) + 18,000 Premier (all). Their profit = 2,000 × 24,000 + 18,000 × 6,500 = 165,000,000. Share = 165,000,000 / 216,500,000 = **76.2%**.

**(c)** Yes, closely. The top 20% of customers give 76.2% of the profit, near the 80% of the Pareto principle.

**(d)** Steep. A Private customer gives $24,000 a year and a Basic customer gives $50. With a steep value skew the bank should give its best customers VIP status, build strong relationships (a relationship manager) and keep providing "surprises". Serve the Basic segment with low-cost channels (app, chatbot, ATM).

**13.2 (a)**

| Segment | Customers | Profit per customer | Segment profit | Share of customers | Share of profit |
|---|---|---|---|---|---|
| Gold | 6,000 | 12,000 − 3,000 = 9,000 | 54,000,000 | 7.5% | 36.6% |
| Regular | 24,000 | 5,000 − 1,800 = 3,200 | 76,800,000 | 30.0% | 52.0% |
| Occasional | 30,000 | 1,500 − 900 = 600 | 18,000,000 | 37.5% | 12.2% |
| Coupon-only | 14,000 | 700 − 760 = −60 | −840,000 | 17.5% | −0.6% |
| Lapsed | 6,000 | 100 − 150 = −50 | −300,000 | 7.5% | −0.2% |
| **Total** | **80,000** |  | **147,660,000** | 100% | 100% |

**(b)** 20% of 80,000 = 16,000 customers. Ranked by profit per customer: 6,000 Gold (all) + 10,000 Regular (part). Their profit = 6,000 × 9,000 + 10,000 × 3,200 = 86,000,000. Share = 86,000,000 / 147,660,000 = **58.2%**.

**(c)** Coupon-only (−$840,000) and Lapsed (−$300,000). Together they lose $1,140,000 a year. This is the idea of the 150–20 rule: the least profitable customers take profit away.

**(d)** Gold: top-tier service to retain them, for example free priority delivery slots, a dedicated service line and personalised offers; each Gold customer gives $9,000 a year. Coupon-only: each one loses $60 a year, so first try to migrate them with low-cost digital offers to full-price baskets; for those who do not change, de-market: a minimum order size or a delivery fee on small coupon orders. Do it openly to limit negative word-of-mouth.

---

## Score sheet

| Topic | Drills right at the first try | Redo on |
|---|---|---|
| 1 Levels of measurement | / 1 | |
| 2 Frequency tables | / 2 | |
| 3 Descriptive statistics | / 4 | |
| 4 Sampling arithmetic | / 3 | |
| 5 t-tests | / 8 | |
| 6 A/B test numbers | / 1 | |
| 7 Linear regression | / 3 | |
| 8 Logistic regression | / 3 | |
| 9 Entropy and ID3 | / 4 | |
| 10 K-means | / 4 | |
| 11 Apriori | / 4 | |
| 12 Collaborative filtering | / 3 | |
| 13 Customer segment profit | / 2 | |

If time is short, do the topics in this order: 9, 11, 5, 3, 2, 13, 10, 12, 7, 8.

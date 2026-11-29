# Question Bank — BI3 Hypothesis Testing and A/B Testing

> **Source:** lecture note 08 and the slides. **Contents:** 40 MCQ · 25 True/False · 15 short questions · 4 long questions · 6 understanding questions.
> **How to use:** cover the answers. Do one section, mark it, and reread the note part named in the answer for every lost mark.
> **Numbers:** every critical value you need is printed in the question, because the exam prints a t-table. Give final answers to 2 decimal places. The slides only show two-tailed tests. A one-tailed test is marked **(extra, not on the slides)**, but the 2025-26 paper used one, so it is practised here.

## Section A — Multiple choice (40 questions, 1 mark each)

### A1. Why we test: samples and sampling error (slides 2–4)

**1.** "The true population condition/characteristics may be different from the result obtained from the sample." Which term fits this description?

A. Type I error  B. Practical significance  C. Sampling error  D. Minimum detectable effect

**2.** A Hong Kong supermarket chain surveys 400 of its 80,000 loyalty members. In the sample, members of the Mong Kok branch spend HKD 12 more per visit than members of the Sha Tin branch. The analyst runs a hypothesis test. Which question does the test answer?
- A. Is HKD 12 large enough to matter for profit?
- B. Is this a significant difference, or simply a sampling error?
- C. Was the sample a census of all members?
- D. Which branch has more members?

### A2. The three types of test and the t-test (slides 5–9)

**3.** Which test is described on the slides as "compare your data with a gold standard"?

A. One-sample test  B. Independent-samples test  C. Paired-samples test  D. ANOVA

**4.** According to the slides, the Z-test is used for:
- A. smaller samples and unknown variance
- B. two readings from the same individuals
- C. more than two groups at the same time
- D. larger samples and known variance

**5.** A bank wants to know whether a new queue system changes waiting time. It records the waiting time of 25 customers at a branch that uses the old system, and of 25 other customers at a branch that uses the new system. Which test fits?

A. One-sample t-test  B. Independent-samples t-test  C. Paired-samples t-test  D. ANOVA

**6.** A telecom company records the monthly data use of the same 40 customers in the month before and in the month after they move to a 5G plan. Which test fits?

A. One-sample t-test  B. Independent-samples t-test  C. Paired-samples t-test  D. ANOVA

**7.** A bubble-tea chain states that a large cup holds 700 ml on average. A consumer group buys 16 large cups and measures each one. Which test fits?

A. One-sample t-test  B. Independent-samples t-test  C. Paired-samples t-test  D. ANOVA

**8.** A gym has two questions. (1) Did the resting heart rate of its 20 members change between January and June? (2) In June, do these 20 members have a different mean heart rate from 20 people who are not members? Which pair of tests fits?
- A. (1) independent-samples, (2) paired-samples
- B. (1) one-sample, (2) independent-samples
- C. (1) paired-samples, (2) one-sample
- D. (1) paired-samples, (2) independent-samples

**9.** Which statement about the paired-samples t-test is correct?
- A. It is also called a dependent t-test, because the two readings come from the same individuals.
- B. It needs two different groups of subjects, formed by random division.
- C. Its degrees of freedom are n₁ + n₂ − 2.
- D. It compares the sample with a manufacturer's claimed value (a gold standard).

### A3. What makes a hypothesis; H0 and H1 (slides 10–15)

**10.** On the slides, scientific statements are ones that:
- A. most experts agree with
- B. can be verified and tested with reference to empirical evidence
- C. have already been proved true by a census
- D. say that nothing is happening

**11.** By the slides' standard, which statement from a marketing team is testable?
- A. "Our app is better than the competitor's app."
- B. "Customers love our brand."
- C. "Users of our app finish a payment in less time than users of the competitor's app."
- D. "Our new logo is nicer than the old one."

**12.** A quality manager's hypothesis is "all phones from this factory pass the drop test". She has tested 5,000 phones and every one passed. Following the slides' horse example, what can she say?
- A. The hypothesis is now proved, because 5,000 is a large sample.
- B. The hypothesis is non-scientific, because it cannot be tested.
- C. The hypothesis must be rejected, because not every phone was tested.
- D. Only that all phones observed so far passed; one failing phone would be enough to reject the hypothesis.

**13.** An online shop compares the mean basket size of two different groups of customers: members and non-members. Which null hypothesis follows the slide wording for this test?
- A. The mean of the differences between the pairs is zero.
- B. The means in the two groups are equal.
- C. The sample mean is equal to the given reference value.
- D. The means in the two groups are not equal.

### A4. Computing and reading t: degrees of freedom, critical value, p-value (slides 16–25)

**14.** On the slides, the level of significance is explained as:
- A. the cutoff we can tolerate; usually 5% (0.05) is used
- B. the probability that the test correctly rejected the null hypothesis
- C. the number of samples minus one
- D. how much change from the baseline you want to detect

**15.** A one-sample t-test gives t = 3.00 (sample mean 206, reference value 200, standard deviation 10, n = 25). The analyst then finds that the correct sample standard deviation is 20, not 10. The mean and n do not change. What is the corrected t-value?

A. 6.00  B. 3.00  C. 1.50  D. 0.75

**16.** An independent-samples t-test compares 14 shops in Kowloon with 18 shops in the New Territories. What are the degrees of freedom?

A. 32  B. 30  C. 31  D. 17

**17.** A student reads the critical value for a one-sample t-test from the row df = 24. How many observations are in the sample?

A. 23  B. 24  C. 26  D. 25

**18.** A shop records the monthly spending of the same 16 customers before and after they join a loyalty programme. It asks: "Is there a significant **increase** in spending at α = 0.05?" Use this extract of the t-table.

| df | Two-tailed 0.05 | One-tailed 0.05 |
|---|---|---|
| 15 | 2.131 | 1.753 |
| 30 | 2.042 | 1.697 |

Which critical value should be used?

A. 1.753  B. 2.131  C. 1.697  D. 2.042

**19.** A call centre promises an average waiting time of 60 seconds. A sample of 16 calls has a mean waiting time of 64 seconds and a standard deviation of 8 seconds. What is the t-value?

A. 0.50  B. 1.94  C. 2.00  D. 8.00

**20.** A two-tailed test at α = 0.05 with df = 20 has the critical value 2.086. The calculated t-value is −2.20. What is the correct decision?
- A. Do not reject H0, because −2.20 is smaller than 2.086.
- B. Reject H0, because |−2.20| = 2.20 is larger than 2.086.
- C. Do not reject H0, because a negative t-value means there is no difference.
- D. Reject H0, because −2.20 is smaller than the significance level 0.05.

**21.** Twenty-five guests rate a hotel before and after a renovation. The mean difference (after − before) is 3 points and the standard deviation of the differences is 10 points. The hotel asks whether ratings **increased**. The one-tailed critical value at 0.05 for df = 24 is 1.711. Which result is correct?
- A. t = 1.50; do not reject H0
- B. t = 1.50; reject H0
- C. t = 7.50; reject H0
- D. t = 0.30; do not reject H0

**22.** Sixteen shops use a new window display and sixteen other shops use the old one. Mean daily sales are HKD 80 thousand (new) and HKD 68 thousand (old). The standard deviations are 12 and 16 (HKD thousand). What is the t-value?

A. 0.43  B. 0.60  C. 9.07  D. 2.40

**23.** Which term "tells you how likely it is that your data could have occurred under the null hypothesis"?

A. Critical t-value  B. Significance level  C. p-value  D. Observed power

### A5. The steps of a test (slides 26–31)

**24.** In the summary flow chart of the steps in hypothesis testing, which step comes immediately after "Choose the level of significance α"?
- A. Formulate H0 and H1
- B. Select an appropriate test
- C. Draw a marketing research conclusion
- D. Collect data and calculate the test statistic

**25.** The summary flow chart gives two routes to the decision. Which statement describes them correctly?
- A. Compare the p-value with α, or see whether the test statistic falls in the rejection region set by the critical value.
- B. Compare the p-value with the critical value, or compare the test statistic with α.
- C. Compare the degrees of freedom with α, or compare the p-value with the sample size.
- D. Compare the test statistic with the p-value, or compare the critical value with α.

### A6. Errors in decisions, α, β and power; limits of the t-test (slides 32–35)

**26.** "Fails to reject a false null hypothesis." Which term fits this description?

A. Type I error  B. Type II error  C. Power of the test  D. Level of significance

**27.** A bank tests a new fraud-alert rule against the old rule. In truth the two rules catch the same share of fraud. Because of an unusual sample, the test shows a significant difference, and the bank pays to roll out the new rule. Which mistake has the bank made?

A. A Type II error  B. An underpowered test  C. A local maximum  D. A Type I error

**28.** A researcher sets α = 0.05. The probability of a Type II error is β = 0.20. What are (i) the probability of correctly not rejecting a true H0 and (ii) the power of the test?
- A. (i) 0.95 and (ii) 0.80
- B. (i) 0.80 and (ii) 0.95
- C. (i) 0.05 and (ii) 0.20
- D. (i) 0.95 and (ii) 0.75

**29.** The sample size is fixed. A researcher lowers α from 0.05 to 0.01. According to the slides, what happens?
- A. β also becomes smaller, so both errors fall.
- B. β stays the same, because β depends only on the data.
- C. β becomes larger, so the power (1 − β) falls.
- D. The power rises, because a Type I error is now less likely.

**30.** In the jury-trial analogy on the slides, H0 is "innocent". Convicting an innocent person corresponds to:
- A. a correct decision with probability 1 − α
- B. the power of the test
- C. a Type II error
- D. a Type I error

**31.** Which method was "developed by Fisher to overcome t-test limitations" and can "compare multiple groups at the same time"?

A. Z-test  B. ANOVA  C. Paired-samples t-test  D. A/B testing

### A7. A/B testing (slides 36–54)

**32.** According to the slides, A/B testing "allows you to understand the ______ of a product change".

A. local maximum  B. sampling error  C. causal impact  D. baseline

**33.** A small online shop has a clear hypothesis about a new banner. A sample-size calculator says the test needs 6,000 visitors in total, but the shop gets only 50 visitors a week. How long would the test take, and which condition for using A/B testing fails?
- A. 12 weeks; there is no clear hypothesis
- B. 120 weeks; the hypothesis cannot be tested within a reasonable timeframe
- C. 120 weeks; there is no clear hypothesis
- D. 12 weeks; the hypothesis cannot be tested within a reasonable timeframe

**34.** "How much change from the baseline (how big or small a lift) you want to detect." Which term fits this description?
- A. Baseline conversion rate
- B. Relative uplift in conversion
- C. Observed power
- D. Minimum detectable effect (MDE)

**35.** A sign-up page has a baseline conversion rate of 40%. The team enters an MDE of 5% in the sample-size calculator. Which true conversion rates is the test designed to detect?

A. 35% or 45%  B. 38% or 42%  C. 39.5% or 40.5%  D. 39.8% or 40.2%

**36.** A checkout page converts 25% of its visitors now. The team wants the test to detect a change to 22.5% or 27.5%. Which MDE should it enter?

A. 2.5%  B. 5%  C. 10%  D. 25%

**37.** Which plan follows the "Run experiment" step on the slides?
- A. Show version A to all users this month and version B to all users next month.
- B. Let each user choose the version he or she prefers.
- C. Randomly divide the users so that 50% see version A and 50% see version B, for a predetermined period.
- D. Show version B to loyal customers and version A to new customers.

**38.** Which of the following is a RESULT (output) of the A/B test calculator on the slides, and not an input?
- A. Visitors and conversions for versions A and B
- B. One-sided or two-sided hypothesis
- C. Confidence
- D. Relative uplift in conversion

**39.** A music app tests a variant with more "Upgrade now" pop-ups. The upgrade rate (the target metric) rises. Three months later the lifetime value of these users is much lower. Which A/B testing consideration does this show?
- A. Be aware of downstream metrics
- B. Be aware of the local maximum
- C. Be aware of statistical vs practical significance
- D. Insufficient sample size

**40.** An A/B test ends and the result is inconclusive. What do the slides tell the team to do?
- A. Go back and rework the hypothesis, and prepare to start the next experiment.
- B. Implement version B, because it is the newer design.
- C. Report the result as a Type I error.
- D. Keep version A and stop testing this page.

### Answers — Section A

| Q | Answer | Why it is right | Why the tempting wrong option is wrong | Note part |
|---|---|---|---|---|
| 1 | C | The slide explains "sampling error" with exactly these words. We study a sample, so the sample result can differ from the population. | A (Type I error) is a wrong decision about H0: it "rejects a true null hypothesis". It is not the gap between sample and population. | Part 1 |
| 2 | B | Slide 4: a hypothesis test answers "Is there a significant difference between 2 groups? Or just an error?" | A is about practical significance ("large enough to actually matter"). A hypothesis test does not answer that. | Part 1 |
| 3 | A | One-sample test: "compare your data with a gold standard". | B (independent-samples) is "compare two groups". There is no gold standard in it. | Part 2 |
| 4 | D | Slide 6: the Z-test is "used for larger sample and known variance". | A swaps both words (smaller, unknown). | Part 2 |
| 5 | B | Two different groups of customers (two branches). Independent-samples test: "compare two groups". | C (paired) needs the same customers measured twice. Here nobody is measured twice. | Part 2 |
| 6 | C | The same 40 customers give two readings at two different times. That is the paired-samples test. | B (independent) would be right only if the "before" customers and the "after" customers were different people. | Part 2 |
| 7 | A | One sample (16 cups) is compared with a claimed value (700 ml). The claim is the "gold standard". | C (paired) also has one group, but it needs two readings for each cup. | Part 2 |
| 8 | D | (1) Same members measured twice: paired. (2) Members against other people: independent. | A swaps the two tests. B is wrong because question (1) has no fixed reference value. | Part 2 |
| 9 | A | Slide 9 calls the paired test a "dependent t-test": "exactly the same people" are measured before and after. | C gives the df of the independent test. For a paired test df = n − 1, where n is the number of pairs. | Parts 2 and 4 |
| 10 | B | Slide 10: scientific statements "can be verified and tested with reference to empirical evidence". | D describes the null hypothesis ("nothing is happening"), not a scientific statement. | Part 3 |
| 11 | C | It names a criterion that can be measured (payment time). It is like "cats are better than dogs at climbing trees". | A is like "cats are better than dogs": there are "no criteria to test against". | Part 3 |
| 12 | D | It is the "all horses are white" case. After a long search "all you can say is that based on your observation so far" it holds. One failing phone (one black horse) is enough to reject it. | A: a large number of passes still does not prove an "all" statement. "The absence of evidence is not evidence of absence." | Part 3 |
| 13 | B | Two different groups, so this is the independent t-test. Its H0: "The means in the two groups are equal". | A is the H0 of the paired test. D is the H1 of the independent test, not the H0. | Part 3 |
| 14 | A | Slides 21–22: the level of significance "can also understand as the cutoff we can tolerate"; "usually 5% (0.05) is used". | B is the observed power in the A/B calculator. D is the MDE. | Part 4 |
| 15 | C | t = (x̄ − μ) ÷ (s ÷ √n). Before: standard error = 10 ÷ √25 = 2, t = 6 ÷ 2 = 3.00. After: standard error = 20 ÷ 5 = 4, t = 6 ÷ 4 = **1.50**. Twice the scatter gives half the t. | A (6.00) moves the wrong way. More scatter makes t smaller: "the greater the scatter of the data, the less a given mean difference matters". | Part 4 |
| 16 | B | Independent samples: df = n₁ + n₂ − 2 = 14 + 18 − 2 = **30**. | A (32) forgets to subtract 2. C (31) subtracts only 1. | Part 4 |
| 17 | D | One sample: df = n − 1, so n = df + 1 = 24 + 1 = **25**. | B (24) treats df as the sample size. | Part 4 |
| 18 | A | The same 16 customers are measured twice, so it is a paired test: df = n − 1 = 15. The question asks about an increase (one direction), so use the one-tailed column: **1.753**. The one-tailed test is **(extra, not on the slides)**, but the 2025-26 paper used it. | C (1.697) uses df = 30. That is the independent formula 16 + 16 − 2, which is wrong for pairs. B (2.131) has the right df but the two-tailed column. | Parts 3 and 4 |
| 19 | C | Standard error = s ÷ √n = 8 ÷ √16 = 2. t = (64 − 60) ÷ 2 = **2.00**. | A (0.50) divides by s and forgets √n. D (8.00) divides s by n and not by √n. | Part 4 |
| 20 | B | Rule: reject H0 if the absolute value of t is larger than the critical value. 2.20 > 2.086. | A forgets the absolute value. The sign of t only shows which mean is larger. | Part 4 |
| 21 | A | Paired test: standard error = 10 ÷ √25 = 2. t = 3 ÷ 2 = **1.50**. 1.50 < 1.711, so do not reject H0. The one-tailed value is used because the question asks about an increase **(extra, not on the slides)**. | B has the right t but the wrong decision. C divides the SD by n (10 ÷ 25 = 0.4) and gets 7.50. | Part 4 |
| 22 | D | Standard error = √(12² ÷ 16 + 16² ÷ 16) = √(9 + 16) = 5. t = (80 − 68) ÷ 5 = **2.40**. | B (0.60) forgets to divide each variance by n: 12 ÷ √(144 + 256) = 12 ÷ 20. | Parts 4 and 5 |
| 23 | C | Slide 24: the p-value "tells you how likely it is that your data could have occurred under the null hypothesis". | D (observed power) is "the probability that the test correctly rejected the null hypothesis". A is the value read from the table. | Part 4 |
| 24 | D | Flow chart order: formulate H0 and H1, select an appropriate test, choose α, then collect data and calculate the test statistic. | A is the first step of the flow chart. Do not mix it up with the worked example, which lists "set significance level" first. | Part 5 |
| 25 | A | Steps 5 and 6: (a) determine the probability and compare it with α, or (b) determine the critical value and see whether the test statistic falls in the rejection region. | B mixes the pairs. The p-value is compared with α. The test statistic is compared with the critical value. | Part 5 |
| 26 | B | Slide 32: Type II error "fails to reject a false null hypothesis". | A (Type I) "rejects a true null hypothesis". | Part 6 |
| 27 | D | H0 (no difference) is true, but the bank rejected it. That is a Type I error, a false alarm. | A (Type II) would be the opposite case: the new rule is really better but the test does not show it. | Part 6 |
| 28 | A | (i) 1 − α = 1 − 0.05 = **0.95**. (ii) Power = 1 − β = 1 − 0.20 = **0.80**. | B swaps the two. D subtracts β from 1 − α, but power uses β only. | Part 6 |
| 29 | C | "The two probabilities are inversely related. Decreasing one increases the other, for a fixed sample size." Smaller α gives larger β, so smaller power. | A: both errors cannot fall together when the sample size is fixed. | Part 6 |
| 30 | D | Convicting an innocent person = rejecting a true H0 = Type I error. | C (Type II) is letting a guilty person go free. | Part 6 |
| 31 | B | Slide 35: ANOVA (analysis of variance) was "developed by Fisher to overcome t-test limitations". | A: the Z-test has the same limits as the t-test ("t-test or z-test can only compare two groups/conditions"). | Part 6 |
| 32 | C | Slide 38: A/B testing "allows you to understand the causal impact of a product change". | A (local maximum) is a risk of A/B testing, not a benefit. | Part 7 |
| 33 | B | 6,000 ÷ 50 = **120 weeks**, which is more than two years. The condition "test the hypothesis within a reasonable timeframe" fails. | D uses a wrong division (12 weeks). C is wrong because the shop does have a clear hypothesis. | Part 7 |
| 34 | D | Slide 45 defines the MDE with these words. | A (baseline) is the "current conversion rate for the product you are testing". B (relative uplift) is a result seen after the test, not a value you plan with. | Part 7 |
| 35 | B | The MDE is relative: 5% × 40% = 2 percentage points. 40% ± 2 = **38% or 42%**. The slide does the same: 20% ± 5% × 20% = 19% or 21%. | A (35% or 45%) treats 5% as percentage points. | Part 7 |
| 36 | C | The change is 2.5 percentage points. Relative to the baseline: 2.5 ÷ 25 = 0.10 = **10%**. | A (2.5%) is the change in percentage points, not the change relative to the baseline. | Part 7 |
| 37 | C | Slide 47: "randomly divides user base into two groups": 50% see A, 50% see B, "for a predetermined period, say 30 days". | A does not divide users randomly. D also is not random: loyal and new customers differ before the test starts. | Part 7 |
| 38 | D | Results on slide 49: significance level / p-value, relative uplift in conversion, observed power. | C (confidence) sounds like a result, but you choose it. It is an input, with the visitors, the conversions and one-side vs two-side. | Part 7 |
| 39 | A | Slide 52: the target metric goes up but LTV goes down "due to excessive monetization prompts". That is a downstream metric. | C is not the problem here. The uplift is not too small; another metric is hurt. | Part 7 |
| 40 | A | Slide 50: "If the test remains inconclusive, go back and rework on your hypothesis and prepare to start the next experiment". | B: you implement only "if there is a clear winner among the variations". | Part 7 |

## Section B — True or False (25 questions, 1 mark each)

**1.** Hypothesis testing provides "a structured approach for evaluating claims or assumptions about a population using empirical evidence".

**2.** Sampling error exists because researchers usually study the whole target population (a census) instead of a sample.

**3.** A probability sample is required because a representative sample allows inductive reasoning (generalization).

**4.** The t-test is a statistical test for comparing the medians of two samples.

**5.** Weighing the same 30 people before a diet and after the diet calls for an independent-samples t-test.

**6.** "A good hypothesis is a falsifiable hypothesis."

**7.** In the independent t-test, the alternative hypothesis H1 states that the means in the two groups are equal.

**8.** The t-value is the standard error divided by the difference between the mean values.

**9.** With a significance level of 5% and 9 degrees of freedom, the critical t-value on the slides is 2.262.

**10.** A one-sample t-test on 31 observations has 31 degrees of freedom.

**11.** The p-value can be calculated from the t-value and the degrees of freedom.

**12.** At the 5% level, we reject H0 when the p-value is greater than 0.05.

**13.** The last step in the summary of the steps in hypothesis testing is to draw a marketing research conclusion.

**14.** The probability of a Type I error is called the level of significance and is set by the researcher.

**15.** In the jury-trial analogy, letting a guilty person go free is a Type I error.

**16.** The slides say that in practice we focus on the manipulation of β, because the Type I error is more complex to handle.

**17.** A t-test or z-test can only compare two groups/conditions and can only use one independent variable.

**18.** In the A/B testing cycle, "Determine sample size" comes before "Construct hypothesis".

**19.** For an e-commerce site, the slides give conversion rate, average order value, subscription rate and click-through rate as example metrics.

**20.** An A/B test usually needs a sample as large as thousands or more, because it needs at least a certain number of conversions (like hundreds).

**21.** The minimum detectable effect is the current conversion rate of the product you are testing.

**22.** In the slides' example (20% baseline, 5% MDE), a test that tries to detect differences smaller than 5% is considered underpowered.

**23.** Statistical significance means that the difference is large enough to actually matter.

**24.** Most A/B testing changes many variables at a time, and this is why the slides warn about the local maximum.

**25.** Holidays are an example of outlier events that can invalidate an A/B experiment.

### Answers — Section B

| Q | T/F | Reason (for a false statement: the corrected statement) |
|---|---|---|
| 1 | T | Slide 2 uses these words, after the definition "a fundamental statistical method for inferring population parameters based on sample data". |
| 2 | F | It is the other way round. Sampling error exists because "instead of asking every one in the target population (census), we usually research only a sample". |
| 3 | T | Slide 3: "Probability sample is required." A representative sample "allows us to do inductive reasoning (generalization)". |
| 4 | F | The t-test is "a statistical test for comparing the **means** of two samples". |
| 5 | F | The same people are measured twice, so it is a **paired-samples** test. The slide calls it a "dependent t-test". |
| 6 | T | Slide 11 says this. A hypothesis must be open to rejection by evidence. |
| 7 | F | That is H0. H1 states that "the mean values in the two groups are **not equal**". |
| 8 | F | Swapped. t = **difference between mean values ÷ standard error**. |
| 9 | T | Slide 23: "a significance level of 5% and 9 degrees of freedom, we get a critical t-value of 2.262". |
| 10 | F | df = n − 1 = 31 − 1 = **30**. |
| 11 | T | Slide 24: the "p-value can be calculated based on the t-value and degree of freedom". Software does this. |
| 12 | F | We reject H0 when the p-value is **smaller** than 0.05 ("usually p<0.05 (same as significance level)"). |
| 13 | T | Step 8 of the flow chart: "Draw a marketing research conclusion". The conclusion must be in words about the business. |
| 14 | T | Slide 32: the probability of a Type I error is α, "called level of significance, set by researcher". |
| 15 | F | Letting a guilty person go free is a **Type II** error (H0 "innocent" is false but is not rejected). Convicting an innocent person is the Type I error. |
| 16 | F | Swapped. "In practice, **type II** error is more complex to handle. So we would only focus on the manipulation of the **Type I** error, α." |
| 17 | T | These are the two limitations on slide 35. ANOVA overcomes them. |
| 18 | F | The order is Observe & metrics design, **Construct hypothesis**, **Determine sample size**, Run experiment, Analyze test results, Take action. |
| 19 | T | Slide 43 lists these four metrics. |
| 20 | T | Slide 45: "Usually has to be as large as thousands or more", "since you need at least a certain number of conversions (like hundreds)". |
| 21 | F | That is the **baseline conversion rate**. The MDE is "how much change from the baseline (how big or small a lift) you want to detect". |
| 22 | T | Slide 46: "If you try to detect differences smaller than 5%, your test is considered underpowered." |
| 23 | F | That is **practical** significance. Statistical significance means "observed mean differences are not likely due to sampling error". |
| 24 | F | "Most A/B testing is done **one variable at a time**." Doing this for a long time is what leads to the local maximum. |
| 25 | T | Slide 54 lists "Outlier events (i.e. Holidays)" among the common problems that can invalidate an experiment. |

## Section C — Short questions (15 questions, 2–6 marks each)

**C1 (3 marks).** Define hypothesis testing. Explain why sampling error makes it necessary.

**C2 (4 marks).** Identify the most suitable test for each study below. Give one reason each time.
- (i) A minibus operator claims that the average trip from Mong Kok to Sai Kung takes 35 minutes. A consumer group times 25 trips.
- (ii) An insurer compares the mean claim amount of 30 customers who bought online with that of 30 other customers who bought through agents.
- (iii) A language app tests the vocabulary score of 20 learners at sign-up, and again after one month.
- (iv) A fast-food chain wants to compare the mean order value of five districts at the same time.

**C3 (3 marks).** State the null hypothesis and the alternative hypothesis, in the slides' wording, for each of the three t-tests.

**C4 (2 marks).** Explain why "a good hypothesis is a falsifiable hypothesis". Use the slides' horse example.

**C5 (3 marks).** Calculate the degrees of freedom for each test.
- (a) A one-sample t-test on 41 bottles.
- (b) An independent-samples t-test on 30 online customers and 32 in-store customers.
- (c) A paired-samples t-test on 25 customers who are measured before and after a campaign.

**C6 (6 marks).** A courier company promises an average delivery time of 48 hours. A random sample of 25 parcels has a mean delivery time of 50.1 hours and a standard deviation of 6 hours. Test at α = 0.05 whether the mean delivery time is different from 48 hours. Name the test, state the hypotheses and show your steps. (Two-tailed critical value at 0.05 for df = 24: 2.064.)

**C7 (5 marks).** A food-delivery platform compares two restaurant partners. Twelve orders from partner X have a mean delivery time of 34.0 minutes and a standard deviation of 5 minutes. Ten orders from partner Y have a mean of 29.5 minutes and a standard deviation of 4 minutes. Test at α = 0.05 whether the mean delivery times are different. (Two-tailed critical value at 0.05 for df = 20: 2.086.)

**C8 (5 marks).** Ten sales staff are trained to use new CRM software. For each person, the change in the number of deals closed (month after − month before) is:

3, 1, 4, 0, 2, 5, −1, 2, 3, 1

The standard deviation of these ten differences is 1.83. Test at α = 0.05 whether the number of deals closed has increased. (One-tailed critical value at 0.05 for df = 9: 1.833.)

**C9 (4 marks).** An analyst compares the mean spending of two different groups of 16 customers each. The result is t = 1.90 with df = 30. Critical values at α = 0.05 for df = 30: two-tailed 2.042, one-tailed 1.697.
- (a) State the decision if H1 is "the two means are not equal". (1 mark)
- (b) State the decision if H1 is "the mean of group 1 is higher than the mean of group 2". (1 mark)
- (c) The software reports a two-tailed p-value of 0.067. State the decision from the p-value. Does it agree with (a)? (1 mark)
- (d) Explain why (a) and (b) give different decisions. (1 mark)

**C10 (4 marks).** A telecom company tests whether a new retention offer changes the average monthly spending of its customers. H0 says the offer makes no difference. Distinguish a Type I error from a Type II error. For each one, state its probability symbol and what the error would mean for this company.

**C11 (3 marks).** State two limitations of the t-test (or z-test). Name the method that overcomes them and say what it can do.

**C12 (3 marks).** The owner of a small tutoring centre says: "I feel our website could be better. Let us run an A/B test this weekend." The website gets about 30 visitors a week. Use the three conditions for A/B testing to recommend whether the owner should run the test.

**C13 (4 marks).** An online shop's checkout page has a baseline conversion rate of 8%. The team sets the minimum detectable effect (MDE) at 25%. The sample-size calculator asks for 2,400 users for each version. The page gets 400 users a day.
- (a) Calculate the conversion rates that the test is designed to detect. (2 marks)
- (b) Calculate how many days the experiment must run. (1 mark)
- (c) The manager now wants the same test to detect a change of only 5%. State the problem. (1 mark)

**C14 (3 marks).** An A/B test calculator shows these results for version B against version A: p-value = 0.03, relative uplift in conversion = 12%, observed power = 85%. The team chose 95% confidence (α = 0.05). Explain what each of the three results tells the team.

**C15 (6 marks).** A product team at an online bookshop did the six things below. They are listed in random order. Identify the A/B testing step for each activity, and list the six steps in the correct order.
- P. Entered the baseline conversion rate and the MDE into an online calculator.
- Q. Read the p-value and the relative uplift from an A/B test calculator.
- R. Studied visitor records and heatmaps, and chose conversion rate as the metric.
- S. Rolled out the winning page to all users.
- T. Wrote "H0: versions A and B have the same conversion rate".
- U. Randomly showed version A to 50% of the users and version B to the other 50%, for 30 days.

### Answers — Section C

**C1.**
1. Hypothesis testing is "a fundamental statistical method for inferring population parameters based on sample data". (1)
2. We usually research only a sample, not everyone (a census). So there is sampling error: "the true population condition/characteristics may be different from the result obtained from the sample". (1)
3. A statistical test is then needed to conclude "what the population characteristics are likely to be". It tells us whether a difference is significant or simply a sampling error. (1)

**C2.**
1. (i) One-sample t-test. One sample (25 trips) is compared with a claimed value, 35 minutes (a "gold standard"). (1)
2. (ii) Independent-samples t-test. The two groups are different customers ("compare two groups"). (1)
3. (iii) Paired-samples t-test. The same 20 learners give two readings at two different times. (1)
4. (iv) ANOVA. A t-test "can only compare two groups/conditions". ANOVA can "compare multiple groups at the same time". (1)

**C3.**
1. One-sample test. H0: "The sample mean is equal to the given reference value (so there is no difference)." H1: the sample mean is not equal to the given reference value. (1)
2. Independent-samples test. H0: "The means in the two groups are equal." H1: the mean values in the two groups are not equal. (1)
3. Paired-samples test. H0: "The mean of the differences between the pairs is zero." H1: the mean of the differences between the pairs is non-zero. (1)

In symbols: μ = μ₀; μ₁ = μ₂; μd = 0. Each H1 replaces "=" with "≠".

**C4.**
1. "All horses are white" can never be proved by looking. However many white horses you see, "there may be some horses hidden that are not white". Remember: "the absence of evidence is not evidence of absence". (1)
2. But the statement can be rejected as soon as we see one horse in another colour (for example black). We do not need to check all horses. So a good hypothesis is one that evidence can reject. That is why we state a null hypothesis and look for evidence to reject it. (1)

**C5.**
1. (a) One sample: df = n − 1 = 41 − 1 = **40**. (1)
2. (b) Independent samples: df = n₁ + n₂ − 2 = 30 + 32 − 2 = **60**. (1)
3. (c) Paired samples: df = n − 1 = 25 − 1 = **24**. Here n is the number of pairs, not the number of readings (50). (1)

**C6.**
1. Test: one-sample t-test, because one sample is compared with a promised value (48 hours). (1)
2. H0: the mean delivery time is equal to 48 hours. H1: the mean delivery time is not equal to 48 hours. (1)
3. Formula: t = (x̄ − μ) ÷ (s ÷ √n). Standard error = 6 ÷ √25 = 1.2. (1)
4. t = (50.1 − 48) ÷ 1.2 = 2.1 ÷ 1.2 = **1.75**. (1)
5. df = 25 − 1 = 24. Critical value = 2.064. Since 1.75 < 2.064, **do not reject H0**. (1)
6. Conclusion: at the 5% level there is not enough evidence that the mean delivery time is different from 48 hours. The extra 2.1 hours in the sample may be sampling error. (1)

Do not write "H0 is proved" or "the mean is 48 hours". We only fail to reject H0.

**C7.**
1. Test: independent-samples t-test, because the orders of X and the orders of Y are two different groups. H0: the two mean delivery times are equal (μ₁ = μ₂). H1: they are not equal (μ₁ ≠ μ₂). (1)
2. Standard error = √(s₁² ÷ n₁ + s₂² ÷ n₂) = √(5² ÷ 12 + 4² ÷ 10) = √(2.0833 + 1.6) = √3.6833 = 1.92. (1)
3. t = (34.0 − 29.5) ÷ 1.92 = 4.5 ÷ 1.92 = **2.34**. (1)
4. df = 12 + 10 − 2 = 20. Critical value = 2.086. Since 2.34 > 2.086, **reject H0**. (1)
5. Conclusion: at the 5% level the mean delivery times of the two partners are significantly different. Partner X is slower than partner Y. (1)

**C8.**
1. Test: paired-samples t-test, because the same ten staff are measured twice. H0: the mean of the differences is zero (μd = 0). H1: the mean of the differences is greater than zero (μd > 0). (1)
2. Mean difference = (3 + 1 + 4 + 0 + 2 + 5 − 1 + 2 + 3 + 1) ÷ 10 = 20 ÷ 10 = **2.0**. (1)
3. Standard error = s_d ÷ √n = 1.83 ÷ √10 = 0.5787. t = (2.0 − 0) ÷ 0.5787 = **3.46**. (1)
4. df = 10 − 1 = 9. Critical value = 1.833. Since 3.46 > 1.833, **reject H0**. (1)
5. Conclusion: at the 5% level there is a significant increase in the number of deals closed after the training. (1)

The slides write H1 as "non-zero" (two-tailed). The question asks about an increase, so H1 uses ">" and the one-tailed critical value **(extra, not on the slides, but used in the 2025-26 paper)**.

**C9.**
1. (a) Two-tailed: 1.90 < 2.042, so **do not reject H0**. The means are not significantly different. (1)
2. (b) One-tailed: 1.90 > 1.697, so **reject H0**. The mean of group 1 is significantly higher. (1)
3. (c) p = 0.067 > 0.05, so do not reject H0. Yes, it agrees with (a). The critical-value route and the p-value route give the same decision. (1)
4. (d) A two-tailed test looks for a difference in both directions, so its critical value is higher (2.042). A one-tailed test looks in one direction only, so its critical value is lower (1.697) and a t of 1.90 can pass it. (1) This explanation is **(extra, not on the slides)**. You must choose the direction from the wording of the question, before you look at the data.

**C10.**
1. Type I error: it "rejects a true null hypothesis". Its probability is α, the level of significance. (1)
2. For the company: the offer really makes no difference, but the test says it does. The company pays for an offer that does not work (a false alarm). (1)
3. Type II error: it "fails to reject a false null hypothesis". Its probability is β. (1)
4. For the company: the offer really changes spending, but the test shows no significant difference. The company drops an offer that works (a missed effect). (1)

**C11.**
1. The t-test or z-test "can only compare two groups/conditions". (1)
2. It "can only use one independent variable". (1)
3. ANOVA (analysis of variance), developed by Fisher, overcomes these limits. It can "compare multiple groups at the same time". (1)

**C12.**
1. Clear hypothesis: not met. "Could be better" is not a clear hypothesis. The owner must name one change and one metric, for example "a larger 'Book a trial lesson' button will raise the booking rate". (1)
2. Sufficient sample size: not met. An A/B test "usually has to be as large as thousands or more". With 30 visitors a week, even 2,000 visitors would take more than a year (2,000 ÷ 30 ≈ 67 weeks). (1)
3. Reasonable timeframe: not met. One weekend gives only a few visitors, and the time needed for a real sample is far too long. Recommendation: do not run an A/B test now. (1)

**C13.**
1. (a) The MDE is relative to the baseline: 25% × 8% = 2 percentage points. (1)
2. So the test is designed to detect a true conversion rate of 8% − 2 = **6%** or 8% + 2 = **10%**. (1)
3. (b) Users needed = 2 × 2,400 = 4,800. Days = 4,800 ÷ 400 = **12 days**. (1)
4. (c) A 5% change is smaller than the MDE of 25%. The slides say that a test that tries to detect differences smaller than the MDE is "underpowered". It will often miss a real change of that size. (1)

**C14.**
1. p-value = 0.03. It is smaller than 0.05, so the team rejects H0 ("versions A and B have the same conversion rate"). The difference is statistically significant. (1)
2. Relative uplift = 12%. This is "your rate of improvements": version B converts 12% better than version A in relative terms. (1) My example: from 10.0% to 11.2%, not from 10% to 22%.
3. Observed power = 85%. This is "the probability that the test correctly rejected the null hypothesis". (1)

**C15.** One mark for each step that is named correctly and placed in the correct position.
1. R — **Observe & metrics design**. (1)
2. T — **Construct hypothesis**. (1)
3. P — **Determine sample size**. (1)
4. U — **Run experiment**. (1)
5. Q — **Analyze test results**. (1)
6. S — **Take action**. (1)

Correct order: R, T, P, U, Q, S. After "Take action" the cycle starts again with a new observation.

## Section D — Long questions (4 questions, 8–15 marks each)

**D1 (12 marks).** Harbour Bank redesigns its mobile app. To see whether customers use the app more, it records the number of log-ins per week for the same 16 customers in the week before and in the week after the redesign. The mean difference (after − before) is 2.0 log-ins. The standard deviation of the differences is 5.0 log-ins. The one-tailed critical value at the 0.05 significance level for df = 15 is 1.753.
- (a) Which statistical test should the bank use, and why? State the null and the alternative hypothesis. (3 marks)
- (b) Perform the test with clear steps and state your conclusion. (5 marks)
- (c) The marketing manager says: "The test proves that the redesign has no effect." Comment on this statement. (2 marks)
- (d) Name the type of error that the bank may have made with its decision in (b). State how its probability is related to the power of the test. (2 marks)

**D2 (14 marks).** TeaGo is a Hong Kong online shop that sells tea gift boxes. About 3,000 people visit its product page every day, and 12% of them add a box to the basket. The designer believes that a larger, orange "Add to basket" button will be more prominent and will raise this rate. The manager asks you to plan an A/B test.
- (a) Is A/B testing suitable for TeaGo? Use the three conditions from the lecture. (3 marks)
- (b) Name a suitable metric. State H0 and H1. State which type of t-test an A/B test is. (3 marks)
- (c) TeaGo enters a baseline conversion rate of 12% and an MDE of 10% into a sample-size calculator. Calculate the conversion rates that the test is designed to detect. State what the slides say about trying to detect smaller differences. (3 marks)
- (d) Describe how TeaGo should run the experiment. (2 marks)
- (e) After the test, the calculator shows a p-value of 0.02 and an observed power of 80% (the team chose 95% confidence). Interpret these two results. State what TeaGo should do next according to the "Take action" step. (3 marks)

**D3 (15 marks).** DayFresh is a supermarket chain. Sixteen of its stores have self-checkout machines and sixteen other stores do not. Last month the mean basket value was HKD 430 (standard deviation HKD 36) in the stores with machines, and HKD 396 (standard deviation HKD 48) in the stores without machines. The two-tailed critical value at 0.05 for df = 30 is 2.042.
- (a) Name the test that DayFresh should use and justify your choice. State H0 and H1. (3 marks)
- (b) Carry out the test at α = 0.05 and state your conclusion. (5 marks)
- (c) Define a Type I error and a Type II error. State which of them DayFresh could have made with its decision in (b). (3 marks)
- (d) The summary of the steps in hypothesis testing gives two ways to reach the decision. Describe both. (2 marks)
- (e) DayFresh now wants to compare four checkout designs at the same time. Explain why a t-test is not suitable, and name the method to use. (2 marks)

**D4 (12 marks).** LionRock Stream is a video-streaming service. For two years its growth team has run A/B tests on the subscription page. Each test changed one small thing (a colour, a word, a button size). The latest test compared the old page (A) with a page that shows many more "Upgrade to Premium" prompts (B). The test ran for five days over the Christmas holiday. Result: B raised the upgrade rate by 0.2%, with a p-value of 0.04. Three months later, the lifetime value (LTV) of the users who saw page B is much lower, because many of them cancelled. An engineer also finds that the tracking code did not record upgrades made in the mobile app.
- (a) Distinguish statistical significance from practical significance. Apply both to the result of page B. (3 marks)
- (b) Explain what "downstream metrics" means and identify the downstream problem in this case. (2 marks)
- (c) Explain the "local maximum" problem and why LionRock Stream is at risk of it. (2 marks)
- (d) Identify three other problems in this case that can invalidate the experiment. (3 marks)
- (e) Recommend what LionRock Stream should do next. (2 marks)

### Answers — Section D

**D1.** Marks: (a) 3, (b) 5, (c) 2, (d) 2.

(a) Test and hypotheses (3 marks)
1. A **paired-samples t-test**, because the same 16 customers are measured twice (before and after). The two sets of readings are dependent. (1)
2. H0: the mean of the differences (after − before) is zero. The redesign does not change the mean number of weekly log-ins (μd = 0). (1)
3. H1: the mean of the differences is greater than zero. The mean number of weekly log-ins increases after the redesign (μd > 0). (1)

The slides write H1 as "non-zero". The bank asks about "more" use, so H1 has a direction and the one-tailed value is used **(extra, not on the slides, but used in the 2025-26 paper)**.

(b) Perform the test (5 marks)
1. Significance level α = 0.05. df = n − 1 = 16 − 1 = 15. (1)
2. Formula: t = (x̄d − 0) ÷ (s_d ÷ √n). (1)
3. Standard error = 5.0 ÷ √16 = 1.25. t = 2.0 ÷ 1.25 = **1.60**. (1)
4. Critical value = 1.753. Since 1.60 < 1.753, t is not in the rejection region. **Do not reject H0.** (1)
5. Conclusion: at the 5% level there is no statistically significant increase in weekly log-ins after the redesign. The rise of 2.0 log-ins in the sample may be sampling error. (1)

(c) Comment (2 marks)
1. The statement is wrong. Not rejecting H0 is not the same as proving H0. The test only says that the evidence is not strong enough to reject "no difference". "The absence of evidence is not evidence of absence." (1)
2. The sample did show a rise of 2.0 log-ins. But there are only 16 customers and the differences are widely scattered (SD 5.0), so the standard error is large and t is small. A real effect may exist that this test did not detect. (1)

(d) Possible error (2 marks)
1. A **Type II error**: the bank "fails to reject a false null hypothesis". This happens if the redesign really increases log-ins. (1)
2. Its probability is β. The power of the test is 1 − β, so a larger β means a lower power. (1)

**D2.** Marks: (a) 3, (b) 3, (c) 3, (d) 2, (e) 3.

(a) Three conditions (3 marks)
1. A clear hypothesis: yes. "A larger, orange button will raise the add-to-basket rate." (1)
2. A sufficient sample size: yes. 3,000 visitors a day gives the "thousands or more" that an A/B test usually needs. (1)
3. A reasonable timeframe: yes. With this traffic the sample is reached in days or a few weeks. So A/B testing is suitable. (1)

(b) Metric, hypotheses, type of test (3 marks)
1. Metric: the **conversion rate**, here the share of visitors who add a box to the basket. (1)
2. H0: versions A and B have the same conversion rate. H1: versions A and B have different conversion rates. (1)
3. "A/B test is an **independent samples test**", because different users see version A and version B. (1)

(c) Sample size (3 marks)
1. The MDE is relative to the baseline: 10% × 12% = 1.2 percentage points. (1)
2. So the test is designed to detect a true conversion rate of 12% − 1.2 = **10.8%** or 12% + 1.2 = **13.2%**. (1)
3. If TeaGo tries to detect differences smaller than the MDE, the test is "considered underpowered". (1)

(d) Run the experiment (2 marks)
1. Randomly divide the users into two groups: 50% see version A (the old button) and 50% see version B (the new button). (1)
2. Run the test for a predetermined period (the slide says "say 30 days") and collect the metric for both groups. (1)

(e) Results and action (3 marks)
1. p-value = 0.02 < 0.05, so reject H0. The difference in conversion rate is statistically significant: it is not likely due to sampling error. (1)
2. Observed power = 80%. This is "the probability that the test correctly rejected the null hypothesis". (1)
3. Take action: there is a clear winner, so "go ahead with the implementation". TeaGo rolls out the winning button. If the test had been inconclusive, TeaGo would "go back and rework" the hypothesis and start the next experiment. (1)

A careful answer adds one line: before the roll-out, check that the uplift is large enough to matter (practical significance).

**D3.** Marks: (a) 3, (b) 5, (c) 3, (d) 2, (e) 2.

(a) Test and hypotheses (3 marks)
1. An **independent-samples t-test**, because the stores with machines and the stores without machines are two different groups. No store is measured twice. (1)
2. H0: the means in the two groups are equal (μ₁ = μ₂). Self-checkout makes no difference to the mean basket value. (1)
3. H1: the means in the two groups are not equal (μ₁ ≠ μ₂). (1)

(b) Carry out the test (5 marks)
1. α = 0.05. df = n₁ + n₂ − 2 = 16 + 16 − 2 = 30. Critical value = 2.042. (1)
2. Formula: t = (x̄₁ − x̄₂) ÷ √(s₁² ÷ n₁ + s₂² ÷ n₂). (1)
3. Standard error = √(36² ÷ 16 + 48² ÷ 16) = √(81 + 144) = √225 = 15. (1)
4. t = (430 − 396) ÷ 15 = 34 ÷ 15 = **2.27**. (1)
5. Since 2.27 > 2.042, **reject H0**. At the 5% level the mean basket values are significantly different. Stores with self-checkout machines have a higher mean basket value. (1)

(c) Errors (3 marks)
1. Type I error: it "rejects a true null hypothesis". Its probability is α. (1)
2. Type II error: it "fails to reject a false null hypothesis". Its probability is β. (1)
3. DayFresh rejected H0. So the only error it could have made is a **Type I error** (if in truth the two means are equal). The probability of this error is α = 0.05. (1)

(d) Two ways to decide (2 marks)
1. The probability route: determine the probability (p-value) of the test statistic and compare it with α. Reject H0 if the p-value is smaller than α. (1)
2. The critical-value route: determine the critical value from the table (using α and df) and see whether the test statistic falls in the rejection region. Reject H0 if the absolute value of t is larger than the critical value. (1)

(e) Four designs (2 marks)
1. A t-test "can only compare two groups/conditions" (and "can only use one independent variable"). Four designs are four groups. (1)
2. Use **ANOVA** (analysis of variance). It can "compare multiple groups at the same time". (1)

**D4.** Marks: (a) 3, (b) 2, (c) 2, (d) 3, (e) 2.

(a) Statistical vs practical significance (3 marks)
1. Statistical significance: "observed mean differences are not likely due to sampling error". Here p = 0.04 < 0.05, so the result of B is statistically significant. (1)
2. Practical significance: the "difference is large enough to actually matter". (1)
3. The uplift is only 0.2%. It is close to the slide example "+0.1% conversion rate". It is probably too small to matter for the business. So the result is statistically significant but not practically significant. (1)

(b) Downstream metrics (2 marks)
1. An experiment can affect other metrics, later in the customer journey, "in unexpected ways". These are downstream metrics, and the team must watch them. (1)
2. Here the target metric (upgrade rate) went up, but LTV went down because of the many monetisation prompts. It is the same pattern as the slide example (upgrade rate +10%, LTV −30%). (1)

(c) Local maximum (2 marks)
1. "Most A/B testing is done one variable at a time." If you continue this for a long time, "it will be impossible for you to arrive at a much better design". You only reach the best version near your present design. (1)
2. LionRock Stream has changed one small thing at a time for two years. So it may be stuck at a local maximum and never find a much better, very different page. (1)

(d) Problems that invalidate the experiment (3 marks, one mark each, any three)
1. Insufficient time: the test ran for only five days. (1)
2. Outlier event: it ran over the Christmas holiday, when users do not behave as usual. (1)
3. Incorrect instrumentation (or a bug): the tracking code did not record upgrades made in the mobile app. (1)
4. Also accepted: insufficient sample size, if you argue that five days cannot give enough users. (1)

(e) Recommendation (2 marks)
1. Do not implement page B. The uplift is not practically significant, LTV is hurt, and the experiment is not valid. (1)
2. Follow "Take action": there is no clear winner, so "go back and rework" the hypothesis and prepare the next experiment. Fix the tracking, run for a long enough predetermined period outside holidays, and measure LTV as well as the upgrade rate. (1)

## Section E — Understand it, do not just memorise it (6 questions)

**E1.** Why does a hypothesis test try to reject "no difference" (H0)? Why does it not try to prove directly that there is a difference?

**E2.** Two coffee shops both find a sample mean serving time 4 seconds above the target. Both timed 16 orders. Shop X gets t = 2.00 and shop Y gets t = 1.00. How is this possible? What would happen to shop X's t-value if it had timed 64 orders with the same mean and the same standard deviation?

**E3.** A researcher says: "To be extra safe I will set α = 0.0001." Why is this not automatically a good idea? What would go wrong at the other extreme, α = 0.50?

**E4.** The slides say "A/B test is an independent samples test". Why is it not a paired-samples test? What would go wrong if a company showed version B only to loyal customers and version A only to new customers?

**E5.** A one-sample test finds a sample mean of 102.5 against a target of 100. The standard deviation is 8. With n = 16 the difference is not significant (two-tailed critical value at 0.05 for df = 15: 2.131). With n = 61 the same difference is significant (for df = 60: 2.000). Explain why. What does this teach about A/B tests, which use thousands of users?

**E6.** How does this lecture build on BI2 (Data and Statistics) and on CRM5 (Marketing Research and Measurement)?

### Answers — Section E

**E1.** A statement such as "all horses are white" can never be proved by collecting more cases, because a case that breaks it may still be hidden: "the absence of evidence is not evidence of absence". But one clear case against it is enough to reject it. So we choose a null hypothesis that "says nothing is happening, nothing is different", and we ask whether the data are strong enough to reject it. The slides say "our work is easier and concrete when going to reject the Null hypothesis". This is also why a conclusion says "reject H0" or "do not reject H0". We never write "H0 is proved".

**E2.** t = difference ÷ standard error, and standard error = s ÷ √n. The difference (4) and n (16) are the same, so the standard deviations must differ. Shop X has s = 8 (standard error = 8 ÷ 4 = 2, t = 4 ÷ 2 = 2.00) and shop Y has s = 16 (standard error = 16 ÷ 4 = 4, t = 4 ÷ 4 = 1.00). This is the slide's point: "the greater the scatter of the data, the less a given mean difference matters". With 64 orders, shop X has standard error = 8 ÷ √64 = 1 and t = 4 ÷ 1 = 4.00, so four times the sample doubles t. (The effect of n follows from the formula; the slide states only the effect of scatter.)

**E3.** α is the probability of a Type I error and β is the probability of a Type II error. "The two probabilities are inversely related. Decreasing one increases the other, for a fixed sample size." With α = 0.0001, H0 is almost never rejected, so β becomes large and the power (1 − β) becomes small: real effects are missed. With α = 0.50, H0 is rejected very easily, and half of all true null hypotheses would be rejected (false alarms). So the "choice depends on the significance or the cost of the errors": choose a smaller α when a Type I error is costly, as in a criminal trial. The words "for a fixed sample size" hint that a larger sample is the way to reduce both errors **(extra, not on the slides)**.

**E4.** In an A/B test each user sees only one version, so the users of A and the users of B are two different groups of people: that is an independent-samples test. A paired test needs two readings from the same individuals. The slides divide the users randomly (50% and 50%), so the two groups are alike except for the version they see. If loyal customers see B, a higher conversion rate for B may come from their loyalty and not from the design. Then the test no longer shows "the causal impact of a product change". (The slides state random division and causal impact separately; the link between them is my explanation, **extra, not on the slides**.)

**E5.** Standard error = s ÷ √n, so with n = 16 the standard error is 8 ÷ 4 = 2 and t = 2.5 ÷ 2 = 1.25, below 2.131. With n = 61 the standard error is 8 ÷ √61 = 1.0243 and t = 2.5 ÷ 1.0243 = 2.44, above 2.000. The difference did not change; only the sample grew, and a larger sample makes the standard error smaller. A/B tests use thousands of users, so their standard error is very small and even a very small uplift (the slide shows "+0.1% conversion rate") can be statistically significant. Statistical significance only says the difference is "not likely due to sampling error". You must still ask the second question: is the difference "large enough to actually matter"?

**E6.** BI2 taught population and sample, parameter and statistic, and that a probability sample is representative but always has some margin of sample error. BI3 starts at that point: because of sampling error we need a test to decide whether a difference is real. BI2 also gave the two numbers inside every t formula: the sample mean and the sample standard deviation (divide by n − 1). BI2 listed "hypothesis testing (p-value)" as a tool of inferential statistics, and BI3 is that tool in detail. CRM5 listed the experiment as a research technique about the "relationship between independent and dependent variables". An A/B test is such an experiment: the version (A or B) is the independent variable and the metric (for example the conversion rate) is the dependent variable (this last mapping is my reading; the slides do not state it).

## The ten most likely questions from this bank

| Rank | Question (e.g. C4) | Why it is likely |
|---|---|---|
| 1 | D1 | Same shape as the 2025-26 final Q22: a paired-samples test with hypotheses, steps, and a comment on the result. It also trains the case where H0 is not rejected. |
| 2 | C2 | "Which test fits this study" is the standard MCQ style and the first mark of every test question. |
| 3 | D3 | The independent-samples test is the fully worked example on the slides (six steps). It is the most likely test to replace the paired test this year. |
| 4 | C6 | The one-sample test is the third formula. Equations may not be provided, so you must know all three. |
| 5 | C10 | Type I and Type II errors fit an MCQ, a true/false item or a 3–4 mark short question. A business case is the usual wrapper. |
| 6 | D2 | "Plan an A/B test for this company" tests the six-step cycle, the hypotheses and the MDE in one case. |
| 7 | D4 | Statistical vs practical significance was examined in 2025-26. The other three A/B considerations are the natural next question. |
| 8 | C13 | The MDE is relative to the baseline. This small calculation is easy to set and easy to get wrong. |
| 9 | C3 | Definitions are marked against the slide wording. H0 and H1 for each test carry the first marks of every calculation. |
| 10 | C15 | The six A/B steps in order are a ready-made 6-mark "list" question. |

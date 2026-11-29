# Question Bank — BI2 Data and Statistics

> **Source:** lecture note 07 and the slides. **Contents:** 40 MCQ · 25 True/False · 15 short questions · 4 long questions · 6 understanding questions.
> **How to use:** cover the answers. Do one section, mark it, and reread the note part named in the answer for every lost mark.

Words inside "quotation marks" are slide wording. Learn them as they are written. A sentence marked **(extra, not on the slides)** is an explanation that helps you understand. It is not slide wording.

All companies and data sets in this bank are invented for practice. Every number was checked with a script. The calculations use the methods of the note: quartile positions (n + 1)/4 and 3(n + 1)/4, the average of the two neighbouring values when a position is not a whole number, and the sample variance with n − 1. Answers that are not exact are rounded to 2 decimal places.

## Section A — Multiple choice (40 questions, 1 mark each)

### A1. Data preparation process (slides 2–10)

**1.** In the data preparation process, which stage comes directly after "Questionnaire checking"?
- A. Coding
- B. Data cleaning
- C. Editing
- D. Selecting a data analysis strategy

**2.** A research firm gets back a questionnaire. The respondent circled "4" for every one of the 30 rating questions. Which reason for an unacceptable questionnaire fits best?
- A. The responses show little variance
- B. One or more pages are missing
- C. The questionnaire was received after the cut-off date
- D. The questionnaire was answered by someone who does not qualify

**3.** An editor finds two unreadable answers on a returned questionnaire. Going back to the respondent is not feasible. The other answers are good, and the team wants to keep them. Which treatment from the slides fits?
- A. Returning to the field
- B. Discarding the unsatisfactory respondent
- C. Selecting a data analysis strategy
- D. Assigning missing values

### A2. Sampling concepts and methods (slides 11–28)

**4.** "A master list of the entire population" is the slide definition of:
- A. a sample unit
- B. a sample frame
- C. a census
- D. a sample

**5.** An insurer has a list of 45,000 policy holders. It wants a systematic random sample of 900. The random starting point is 12. Which policy holder is the THIRD one selected?
- A. 36
- B. 62
- C. 112
- D. 162

**6.** A university believes that opinions about a new canteen differ between its four faculties but are similar inside each faculty. It randomly selects students from EVERY faculty, in proportion to the size of the faculty. Which sampling method is this?
- A. Stratified random sampling
- B. Cluster sampling
- C. Quota sampling
- D. Systematic random sampling

**7.** A fast-food chain assumes that its 40 branches in Kowloon have very similar customers. To save time and cost, it randomly picks 6 branches and interviews customers only at those branches. Which sampling method is this?
- A. Stratified random sampling
- B. Convenience sampling
- C. Purposive judgment sampling
- D. Cluster sampling

**8.** In a town, 35% of the adults are aged under 40 and 65% are aged 40 or over. A quota sample of 800 adults must follow the same percentages. How many respondents aged under 40 are needed?
- A. 35
- B. 280
- C. 400
- D. 520

**9.** Which pair of strength and weakness belongs to CLUSTER sampling on the slides?
- A. Strength: easy to implement, cost-effective. Weakness: imprecise, difficult to compute and interpret results
- B. Strength: includes all important subpopulations. Weakness: expensive
- C. Strength: easily understood, results projectable. Weakness: difficult to construct a sampling frame
- D. Strength: can estimate rare characteristics. Weakness: time-consuming

**10.** Which statement correctly distinguishes stratified sampling from quota sampling?
- A. Stratified sampling is a non-probability method; quota sampling is a probability method
- B. Quota sampling takes respondents from every subgroup; stratified sampling takes them from only a few subgroups
- C. Stratified sampling selects randomly inside each subgroup; quota sampling only sets a number for each subgroup and is a non-probability method
- D. Stratified sampling needs no stratification variable; quota sampling needs one

**11.** A researcher must interview owners of a rare vintage camera. She finds three owners and asks each of them to introduce other owners. Which sampling method is this?
- A. Convenience sampling
- B. Referral (snowball) sampling
- C. Purposive judgment sampling
- D. Cluster sampling

**12.** "Created via the use of banners, pop-ups, or other online devices that invite website visitors to take part in the survey." Which online sampling technique is described?
- A. Online panels
- B. E-mail list samples
- C. Snowball samples
- D. River samples

### A3. Sample size and accuracy (slides 29–33)

**13.** In a random sample of 400 customers, 60% are satisfied. The slide table gives a margin of sample error of ±4.9% for a sample of 400. The result for the population is expected to lie between:
- A. 55.1% and 64.9%
- B. 56.9% and 63.1%
- C. 50.2% and 69.8%
- D. 59.0% and 61.0%

**14.** Which statement about sample size and accuracy is correct according to the slides?
- A. A random sample must be at least 10% of the population to be accurate
- B. A larger random sample has a larger margin of sample error
- C. The only perfectly accurate sample is a census
- D. The margin of sample error cannot be calculated

**15.** Which method of deciding the sample size do the slides call an "unscientific rule", for example "sample 10% of the population"?
- A. Conventional sample size specification
- B. Cost basis of sample size specification
- C. Statistical analysis requirements sample size specification
- D. Arbitrary "percent rule of thumb" sample size

### A4. Types of data, coding and encoding (slides 34–53)

**16.** Which two scales of measurement are qualitative (categorical)?
- A. Interval and ratio
- B. Nominal and ordinal
- C. Ordinal and interval
- D. Nominal and ratio

**17.** A bank stores "the calendar year in which the account was opened" (for example 2015 or 2021). Which level of measurement is this?
- A. Nominal
- B. Ordinal
- C. Interval
- D. Ratio

**18.** Which statement is correct?
- A. Monthly income in HKD is ratio data, because HKD 0 means no income and HKD 40,000 is twice HKD 20,000
- B. A calendar year is ratio data, because the year 2000 is twice the year 1000
- C. A course grade (A, B+, D) is interval data, because grades can be put in order
- D. A staff ID number is ratio data, because it is written with digits

**19.** Which of the following is CROSS-SECTIONAL data?
- A. The monthly sales of one branch over three years
- B. The daily closing price of one stock over one month
- C. The weekly number of complaints at one call centre during one year
- D. The sales of 30 branches on 1 December

**20.** A survey variable INCOME_BAND has three categories: Low, Middle, High. Which coding is NOT appropriate?
- A. 0 = Low, 1 = Middle, 2 = High
- B. 0 = Middle, 1 = High, 2 = Low
- C. 2 = Low, 1 = Middle, 0 = High
- D. 1 = Low, 2 = Middle, 3 = High

**21.** A nominal variable DISTRICT has 18 categories. After one-hot encoding, DISTRICT is represented by:
- A. 18 columns, with exactly one 1 in each customer's row
- B. 18 columns, with eighteen 1s in each customer's row
- C. 1 column that holds a number from 0 to 17
- D. 2 columns, one for the value 0 and one for the value 1

**22.** A retailer one-hot encodes a product variable that has 300 categories. It has data on only 500 customers. A data scientist warns that the model will become complex, slow to train and may overfit. Which disadvantage from the slides is she describing?
- A. The problem of ordinality
- B. Inconsistent answers such as "M" and "Male"
- C. Increased dimensionality
- D. Sampling frame error

**23.** Discrete quantitative data usually result from:
- A. measuring
- B. counting
- C. ranking
- D. classifying

### A5. Big data (slides 54–56)

**24.** Which list gives the characteristics of big data on the slides?
- A. Volume, value, validity
- B. Velocity, variance, volume
- C. Variety, visibility, velocity
- D. Volume, velocity, variety

**25.** Which term names the programming paradigm for "processing data sets with a parallel distributed algorithm on a cluster"?
- A. MapReduce
- B. Hadoop Distributed File System (HDFS)
- C. Stream analytics
- D. Cloud computing

### A6. What statistics is (slides 57–71)

**26.** A factory claims that the mean life of ALL its batteries is 500 hours. A random test of 50 batteries gives a mean life of 492 hours. Which is the parameter?
- A. The 50 tested batteries
- B. 492 hours
- C. 500 hours
- D. All batteries that the factory produces

**27.** A manager surveys 300 shoppers. He then reports to the board that "about 40% of ALL shoppers in Hong Kong prefer self-checkout". Moving from the sample result to a statement about the population is:
- A. descriptive statistics
- B. inferential statistics (statistical inference)
- C. data coding
- D. a census

**28.** On the slide "Overview of statistical methods", which item belongs to INFERENTIAL statistics?
- A. Mode
- B. Interquartile range
- C. Standard deviation
- D. Hypothesis testing (p-value)

### A7. Measures of central tendency (slides 72–79)

**29.** The numbers of orders on six days were 14, 9, 21, 12, 30, 16. What is the median?
- A. 14
- B. 15
- C. 16
- D. 17

**30.** Which measure do the slides call "especially useful in describing nominal and ordinal levels of measurement"?
- A. Mode
- B. Mean
- C. Median
- D. Variance

**31.** The monthly salaries (in HKD thousand) of five staff are 22, 24, 25, 27, 152. Which statement is correct?
- A. The mean is 25 and the median is 50
- B. The mean (50) represents most of the staff better than the median does
- C. The mode is 152
- D. The median (25) is more representative, because it is not affected by the extreme value 152

### A8. Frequency distributions (slides 80–93)

**32.** A frequency table has the classes 40–49, 50–59 and 60–69. What is the class midpoint of the first class?
- A. 40
- B. 44
- C. 44.5
- D. 45

**33.** An analyst has 40 values. The largest value is 94.6 and the smallest is 5.2. She decides to use 6 classes. Following the slide method, the class width is:
- A. 15
- B. 16.63
- C. 34
- D. 89.4

**34.** A frequency table of 120 customers has four classes with the frequencies 12, 18, 54 and 36. What is the relative frequency of the SECOND class?
- A. 0.10
- B. 0.15
- C. 0.18
- D. 0.25

**35.** The class frequencies of a table, in order, are 6, 11, 9 and 4. What is the cumulative frequency of the THIRD class?
- A. 9
- B. 17
- C. 20
- D. 26

### A9. Shapes of distributions (slides 94–99)

**36.** The marks of a test have a mean of 62, a median of 68 and a mode of 74. The distribution is:
- A. symmetric
- B. positively skewed (skewed to the right)
- C. negatively skewed (skewed to the left)
- D. normal

**37.** The weights of bags of rice from a packing line are approximately normally distributed, with a mean of 50 kg and a standard deviation of 0.4 kg. About what percentage of the bags weigh between 49.6 kg and 50.4 kg?
- A. 50%
- B. 68.27%
- C. 95.44%
- D. 100%

### A10. Measures of dispersion (slides 102–115)

**38.** A sorted data set has n = 14 values. The position of Q1 is (14 + 1)/4 = 3.75. According to the slide method, Q1 is:
- A. the 3rd value
- B. the 4th value
- C. 3.75
- D. the average of the 3rd and 4th values

**39.** According to the slides, what is the major shortcoming of the range?
- A. It gives no information on the dispersion of the values between the two end points
- B. It is difficult to compute
- C. It divides by n − 1 and not by n
- D. It can only be used for nominal data

**40.** A sample has the four values 2, 4, 6, 8. What is the sample variance?
- A. 2.58
- B. 5.00
- C. 6.67
- D. 20.00

### Answers — Section A

| Q | Answer | Why it is right | Why the tempting wrong option is wrong | Note part |
|---|---|---|---|---|
| 1 | C | The slide order is: preliminary plan → questionnaire checking → editing → coding → data cleaning → selecting a data analysis strategy. Editing is the next stage. | A (coding) comes one stage later. First you treat the bad questionnaires (editing). Then you turn the answers into numbers (coding). | Part 1, six-stage process |
| 2 | A | The same answer for every question means "the responses show little variance". The respondent probably did not think about each question. | D is tempting, but nothing says that the person does not qualify. The problem is the pattern of the answers, not the person. | Part 1, questionnaire checking |
| 3 | D | "If returning the questionnaires to the field is not feasible, the editor may assign missing values to unsatisfactory responses." Only the bad answers are marked as missing. The good answers stay. | B (discarding) throws away the whole respondent, so the good answers are lost too. A is not possible in this case. | Part 1, editing |
| 4 | B | A sample frame is "a master list of the entire population". The sample is drawn from this list. | A (sample unit) is "the basic level of investigation". It is one member, not a list. | Words you need; Part 2 |
| 5 | C | Skip interval = population size ÷ sample size = 45,000 ÷ 900 = 50. Selected: 12, 62, 112, … The third one is 112. | B (62) is the second member. D (162) is the fourth. A (36) wrongly multiplies 12 by 3. | Part 2, systematic |
| 6 | A | The groups are alike inside and different from each other, so they are strata. Students are drawn at random from EACH faculty. That is stratified random sampling. | B (cluster) would pick only a few faculties and leave the others out. C (quota) also uses subgroups, but it does not select at random inside them. | Part 2, stratified vs cluster |
| 7 | D | The branches are a few similar clusters, and each one "represents the population". Sampling only a few clusters saves time and cost. | A (stratified) needs a sample from every group, and the groups must be different from each other. Here the groups are similar. | Part 2, cluster |
| 8 | B | 35% × 800 = 280 respondents aged under 40. The other 520 are aged 40 or over. | D (520) is the number for the other group. C (400) splits the sample half and half and ignores the population percentages. A (35) is the percentage, not a number of people. | Part 2, quota |
| 9 | A | Slide table: cluster sampling is "easy to implement; cost effective" but "imprecise; difficult to compute and interpret results". | B is stratified sampling. This is the usual mix-up, because both methods use groups. C is simple random sampling. D is snowball sampling. | Part 2, strengths and weaknesses |
| 10 | C | Both methods split the population into subgroups. Stratified sampling does "random sampling in EACH stratum", so it is a probability method. Quota sampling only sets a number for each subgroup, and it is on the non-probability list. | A swaps the two families. B is wrong because stratified sampling takes from EVERY stratum. "Only a few groups" describes cluster sampling. | Part 2, quota vs stratified |
| 11 | B | Referral or snowball sampling: "recruit by friend or respondents' referral". The slide table says it "can estimate rare characteristics". | C (purposive judgment) means the researcher chooses the sample by her own judgment. Here the respondents bring in the next respondents. | Part 2, non-probability methods |
| 12 | D | River samples are "created via the use of banners, pop-ups, or other online devices that invite website visitors to take part in the survey". | A (online panels) are "large numbers of individuals who have agreed to participate in online surveys". They agreed before the survey. They are not caught by a banner. | Part 2, online sampling |
| 13 | A | 60% − 4.9% = 55.1% and 60% + 4.9% = 64.9%. | B uses ±3.1%, the margin for a sample of 1,000. C uses ±9.8% (sample of 100). D uses ±1.0% (sample of 10,000). | Part 2, sample size and accuracy |
| 14 | C | First axiom: the only perfectly accurate sample is a census. Every random sample has some margin of sample error. | A is the "percent rule of thumb", which the slides call unscientific. B is the wrong way round: "the larger a probability sample is, the more accurate it is". D is wrong: the margin can be calculated and written as ±%. | Part 2, eight axioms |
| 15 | D | Arbitrary "percent rule of thumb": an "unscientific rule to decide sample size, such as 'sample 10% of the population'". | A (conventional) is "based on field/industry norms". It follows what the industry usually does, not a fixed percentage. | Part 2, other ways to set sample size |
| 16 | B | Qualitative data are "either the nominal or ordinal scale of measurement". | C is half right only: ordinal is qualitative, but interval is quantitative. A gives the two quantitative scales. | Part 3, four scales |
| 17 | C | The slide example of interval data is "Years 1000, 2000, 1776, and 1492". Differences are meaningful (2021 − 2015 = 6 years), but there is "no natural zero starting point". | D (ratio) needs a zero that means "none of the quantity". The year 0 does not mean "no time", and 2000 is not "twice" 1000. | Part 3, four scales |
| 18 | A | Ratio data have "a natural zero starting point (where zero indicates that none of the quantity is present)", so "differences and ratios are meaningful". | B: a year is interval data. C: grades can only be ranked, and the gaps between them are not measured, so they are ordinal. D: an ID number is only a label, so it is nominal. | Part 3, decision steps |
| 19 | D | Cross-sectional data are "measured at the same or approximately the same point of time": many branches, one day. | A, B and C each follow ONE thing at regular intervals of time. That is time series data. | Part 3, other types |
| 20 | B | INCOME_BAND is ordinal. In B, "data has an inherent order but coding does not follow that order" (Middle 0, High 1, Low 2). | C looks wrong but is fine. The slides allow the reverse order, because it still follows the order of the categories. | Part 3, coding |
| 21 | A | One-hot encoding creates "a separate column … for each category": 18 columns. Each customer has one district, so one column holds 1 and the other 17 hold 0. | C is ordinal (label) encoding: one number per category. For a nominal variable the numbers 0–17 show an order that is not real. | Part 3, encoding |
| 22 | C | "Increased dimensionality": a separate column for each category "can make the model more complex and slow to train and easily overfit if sample size is small". | A (ordinality) is the problem that one-hot encoding SOLVES. It is not a problem that it causes. | Part 3, one-hot disadvantages |
| 23 | B | Discrete data "usually result from counting", for example the number of customers who arrived in 2 minutes. | A (measuring) gives continuous data, for example the elapsed time of a production run or your height. | Part 3, discrete or continuous |
| 24 | D | The slide lists three characteristics of big data: volume, velocity, variety (the 3 Vs). | A, B and C each contain a word that is not on the slide (value, validity, variance, visibility). | Part 4 |
| 25 | A | Processing: "processing data sets with a parallel distributed algorithm on a cluster" is the "MapReduce programming paradigm". | B (HDFS) is the STORING side: it stores the data in chunks on different machines. | Part 4 |
| 26 | C | A parameter is a summary measure of a population. 500 hours is the claimed mean of ALL batteries. | B (492 hours) is the mean of the 50 tested batteries, so it is a statistic. A is the sample and D is the population. They are groups, not summary numbers. | Part 5, shuttlecock activity |
| 27 | B | He "generalized the information (statistics) collected from a smaller group (sample)" to the population. "This is statistical inference (inferential statistics)." | A (descriptive) only summarises the 300 shoppers, for example "40% of our sample prefer self-checkout". | Part 5 |
| 28 | D | The overview slide puts "estimation of parameters" and "hypothesis testing (p-value)" under inferential statistics. | A, B and C are descriptive. Mode is central tendency. Standard deviation and interquartile range are dispersion. | Part 5, table |
| 29 | B | Sorted: 9, 12, 14, 16, 21, 30. n is even, so the median is (14 + 16) ÷ 2 = 15. | D (17) is the mean (102 ÷ 6). A and C are the two middle values. You must average them. | Part 6 |
| 30 | A | "Mode is especially useful in describing nominal and ordinal levels of measurement." You can count how often each category appears. | B (mean) needs arithmetic. The slide says that nominal data "cannot be used for arithmetic calculation". | Part 6 |
| 31 | D | Mean = 250 ÷ 5 = 50 and median = 25. Four of the five staff earn 22 to 27, so 25 describes them. The median "is not affected by any extreme observations". | B: the mean (50) is pulled up by 152 and is far from every salary. A swaps the two values. C: every value appears once, so 152 is not the mode. | Part 6 |
| 32 | C | Class midpoint = (lower limit + upper limit) ÷ 2 = (40 + 49) ÷ 2 = 44.5. | D (45) uses the next lower limit: (40 + 50) ÷ 2. The upper class limit of this class is 49, not 50. | Part 7, vocabulary |
| 33 | A | Class width = range ÷ number of classes = (94.6 − 5.2) ÷ 6 = 89.4 ÷ 6 = 14.9, rounded up to 15. | D (89.4) is the range itself. B adds the two end values instead of subtracting them. C is 40 − 6, which has no meaning. | Part 7, how many classes |
| 34 | B | Relative frequency = class frequency ÷ total number of observations = 18 ÷ 120 = 0.15. | D (0.25) is the cumulative relative frequency, (12 + 18) ÷ 120. A (0.10) belongs to the first class. C reads the frequency 18 as 18%. | Part 7, relative and cumulative frequency |
| 35 | D | Cumulative frequency is the running total: 6, 17, 26, 30. Third class: 6 + 11 + 9 = 26. | A (9) is the frequency of the class itself. B (17) is the cumulative frequency of the second class. C (20) forgets the first class. | Part 7, relative and cumulative frequency |
| 36 | C | Mean < median < mode (62 < 68 < 74). A few very low marks pull the mean to the left tail: negatively skewed. | B (positively skewed) has the opposite order: mode < median < mean. The skew is named after the side of the tail. | Part 8 |
| 37 | B | 49.6 kg and 50.4 kg are one standard deviation below and above the mean (50 ± 0.4). One SD either side of the mean "covers 68.27% of the data". | C (95.44%) is for two standard deviations, which is 49.2 kg to 50.8 kg here. | Part 8, normal distribution |
| 38 | D | When the position is not a whole number, the slides take the average of the two neighbouring values: here the 3rd and the 4th. | B rounds 3.75 up to 4. The slides do not round: on slide 114 the 2.75th item is "the average of 2nd and 3rd items". | Part 9, formulas |
| 39 | A | The slide: its "major shortcoming is its failure to provide information on the dispersion of the values between the two end points". | B is the opposite. The ease of computing is the "major advantage" of the range. | Part 9 |
| 40 | C | Mean = 5. Squared deviations: 9 + 1 + 1 + 9 = 20. s² = 20 ÷ (4 − 1) = 6.67. | B (5.00) divides by n = 4. A (2.58) is the standard deviation. D (20) is only the sum of the squared deviations. | Part 9, formulas |

## Section B — True or False (25 questions, 1 mark each)

**1.** In the data preparation process, coding comes before editing.

**2.** A questionnaire that is received after the pre-established cut-off date may be unacceptable.

**3.** Statistically adjusting the data includes standardization and re-coding.

**4.** A census requires information from everyone in the population.

**5.** In probability sampling, the probability of selecting each unit in the target population is unknown.

**6.** In systematic random sampling, the skip interval equals the sample size divided by the population size.

**7.** In cluster sampling, the elements inside each cluster are heterogeneous and the clusters are similar to each other.

**8.** Convenience sampling is recommended for descriptive and causal research.

**9.** A test market in a city that is regarded as representative of the country is an example of purposive judgment sampling.

**10.** Exploratory research favours probability sampling.

**11.** According to the slide table, a random sample of 1,000 has a margin of sample error of about ±3.1%.

**12.** A random sample must be a large percentage of the population to have a small margin of sample error.

**13.** Nominal data are only for classification of observations, and no particular order can be identified.

**14.** Ratio data have no natural zero starting point.

**15.** Continuous quantitative data usually result from counting.

**16.** Breaking age into the categories 0–9, 10–19, 20–39, 40–59 and 60 or older creates an ordinal categorical variable.

**17.** One-hot encoding reduces the number of columns in a data set.

**18.** HDFS stores a copy or two of each chunk of data in different locations on the network.

**19.** In the Green Phone example, the 500 smartphone owners who were surveyed are the population.

**20.** Descriptive statistics is concerned with summarizing and describing information from the data collected.

**21.** If the number of observations is even, the median is the average of the two middle values.

**22.** For 50 to 200 observations, the slides suggest 5–7 classes.

**23.** Relative frequency is useful for comparing distributions that have different numbers of observations.

**24.** The range is the difference between the third quartile and the first quartile.

**25.** The standard deviation is the square root of the variance.

### Answers — Section B

| Q | T/F | Reason (for a false statement: the corrected statement) |
|---|---|---|
| 1 | F | Swapped pair. Editing comes before coding. The order is: plan → questionnaire checking → editing → coding → data cleaning → analysis strategy. |
| 2 | T | It is one of the six reasons on slide 5: "The questionnaire is received after the pre-established cut-off date." |
| 3 | T | The slide gives exactly these two examples: "e.g. standardization and re-coding". Adjusting means creating new variables or modifying existing ones. |
| 4 | T | Slide wording: "A census requires information from everyone in the population." A sample asks only a subset. |
| 5 | F | Wrong owner. In probability sampling each unit has a KNOWN probability (usually an equal chance). "Unknown" describes non-probability sampling. |
| 6 | F | Swapped pair. Skip interval = target population size ÷ sample size. Slide example: 100,000 ÷ 1,000 = 100. |
| 7 | T | Slide 18: "a few similar/identical clusters", and "elements in each cluster are heterogeneous". This is the opposite of strata. |
| 8 | F | The slide table says the opposite: convenience sampling is "not recommended for descriptive or causal research". Its other weaknesses are selection bias and a sample that is not representative. |
| 9 | T | This is the slide example of purposive judgment sampling. The sample is chosen "based on researcher's/interviewer's judgment". |
| 10 | F | Swapped pair. Exploratory research favours non-probability sampling. Conclusive research favours probability sampling. |
| 11 | T | Slide table: 1,000 → ±3.1%. Compare 100 → ±9.8% and 10,000 → ±1.0%. |
| 12 | F | A random sample can be a tiny percent of the population and still have a small margin of sample error. The margin depends on the sample size, not on the share of the population. |
| 13 | T | Slide wording for nominal data: "only for classification of observations and no particular order would be identified". Example: colour. |
| 14 | F | Wrong owner. Ratio data HAVE a natural zero starting point. Interval data have no natural zero. |
| 15 | F | Swapped pair. Continuous data usually result from measuring. Counting gives discrete data. |
| 16 | T | Slide 49 (AGECAT): a continuous variable is broken into chosen categories "by creating an ordinal categorical variable". |
| 17 | F | One-hot encoding INCREASES the number of columns: "a separate column is created for each category". This is the "increased dimensionality" disadvantage. |
| 18 | T | Slide 55: HDFS will "store a copy or two of this chunk in different locations on the network". |
| 19 | F | Wrong owner. The 500 owners are the sample. The population is all smartphone owners. |
| 20 | T | Slide wording: descriptive statistics "concerns with summarizing and describing information from data collected". |
| 21 | T | Slide 75: "If we have an even number of data, get the average of the middle two values." Example: (29 + 30)/2 = 29.5. |
| 22 | F | Wrong number. For 50–200 observations the slides suggest 7–9 classes. 5–7 classes is for fewer than 50 observations. |
| 23 | T | Slide 91: "Relative frequency is useful in comparing distributions while the number of observations of them are different." |
| 24 | F | Swapped pair. That is the inter-quartile range (IQR = Q3 − Q1). The range is the largest value minus the smallest value. |
| 25 | T | Slide 106: "The standard deviation of a set of measurements is the square root of the variance of the measurements." |

## Section C — Short questions (15 questions, 2–6 marks each)

**C1 (6 marks).** A research firm ran a paper survey of adult credit-card holders in Hong Kong. The closing date was 31 October. Four of the returned questionnaires have problems:

| Questionnaire | Problem |
|---|---|
| (i) | Page 3 of the 4 pages is not there. |
| (ii) | The questionnaire arrived on 14 November. |
| (iii) | It was filled in by a 15-year-old who has no credit card. |
| (iv) | Every "choose ONE answer" question has two or three boxes ticked. |

- (a) Identify the reason from the slides that makes each questionnaire unacceptable. (4 marks)
- (b) State TWO of the three treatments of unsatisfactory responses that the editor could use for questionnaire (iv). Say what is done in each. (2 marks)

**C2 (3 marks).** Distinguish "data cleaning" from "statistically adjusting the data". Give the two examples of statistical adjustment that the slide names.

**C3 (5 marks).** FitZone is a gym chain with 6,000 members on three plans: 3,000 Basic, 2,100 Plus and 900 Premium. Past data show that gym usage is very different between the plans but similar among members of the same plan. Management wants to survey 400 members, and every plan must be represented.

- (a) Recommend a probability sampling method. Justify it with two points from the slides. (3 marks)
- (b) Calculate how many members to select from each plan if the sample follows the population proportions. (2 marks)

**C4 (4 marks).** Identify the sampling method in each situation. State also whether it is a probability or a non-probability method.

- (i) Interviewers stand at an exit of Mong Kok MTR station at lunch time and interview whoever walks past.
- (ii) An online shop gives each of its 20,000 customers a number and uses random numbers to select 500 of them.
- (iii) A researcher needs 150 men and 150 women. The interviewers may choose any people they like until both numbers are reached.
- (iv) A consultant picks the five shops that she believes are the most typical of the whole chain.

**C5 (6 marks).** For each of these three methods, give ONE strength and ONE weakness from the slides: (a) convenience sampling, (b) quota sampling, (c) simple random sampling.

**C6 (4 marks).** A drinks company asks customers: "Do you prefer the new recipe?" The slide table gives these margins of sample error: sample of 100 → ±9.8%; sample of 1,000 → ±3.1%; sample of 10,000 → ±1.0%.

- (a) In a random sample of 100 customers, 56% prefer the new recipe. State the range for the population. (1 mark)
- (b) In a random sample of 1,000 customers, 56% prefer the new recipe. State the range for the population. (1 mark)
- (c) In which of the two cases is the whole range above 50%? What does this show about sample size? (1 mark)
- (d) Use the table and one axiom from the slides to explain why the company may decide NOT to pay for 10,000 interviews. (1 mark)

**C7 (5 marks).** For each item, state the level of measurement and whether the data are discrete, continuous or not applicable (N/A).

- (a) Size of a drink (small, medium, large)
- (b) Number of credit cards that a customer holds
- (c) Brand of the customer's smartphone
- (d) Volume of petrol bought, in litres
- (e) Temperature inside a refrigerated truck, in °C

**C8 (4 marks).** A survey data file has two problems. The variable SEX contains the answers "Male", "Female", "M" and "F". The variable EDUCATION is coded 0 = University, 1 = Primary school, 2 = Graduate school, 3 = Secondary school.

- (a) Explain how coding solves the problem with SEX. (1 mark)
- (b) Explain why the coding of EDUCATION is not appropriate, and give an appropriate coding. (2 marks)
- (c) What should accompany the data set so that every user knows what each value means? (1 mark)

**C9 (2 marks).** A retailer has two data sets: (i) the daily revenue of its Mong Kok shop for the last 90 days; (ii) the revenue of each of its 25 shops on 11 November. State which data set is time series data and which is cross-sectional data. Give the reason for each.

**C10 (5 marks).** Brew & Co. is a coffee chain with 90,000 loyalty-card members. Head office believes that the average spend per visit of ALL members is HKD 50. An analyst randomly selects 250 members and finds that their average spend per visit is HKD 46.80. She then tells head office: "The average spend of all our members is probably below HKD 50."

- (a) Identify the population and the sample. (2 marks)
- (b) State whether HKD 50 is a parameter or a statistic, and whether HKD 46.80 is a parameter or a statistic. (2 marks)
- (c) Is the analyst's last sentence descriptive statistics or inferential statistics? Give the reason. (1 mark)

**C11 (4 marks).** The numbers of product returns at a shop on 10 days were:

6, 4, 15, 3, 4, 9, 2, 5, 4, 8

- (a) Calculate the mean, the median and the mode. (3 marks)
- (b) Describe the shape of the distribution. (1 mark)

**C12 (5 marks).** A telecom company grouped the monthly mobile data use (in whole GB) of 50 customers:

| Data use (GB) | 0–9 | 10–19 | 20–29 | 30–39 | 40–49 |
|---|---|---|---|---|---|
| Frequency | 8 | 14 | 16 | 9 | 3 |

- (a) State the class width and the class midpoint of the third class. (2 marks)
- (b) Calculate the relative frequency and the cumulative frequency of every class. (2 marks)
- (c) What proportion of the customers used 30 GB or more? (1 mark)

**C13 (3 marks).** The weights of packets of tea from a packing machine are approximately normally distributed, with a mean of 250 g and a standard deviation of 4 g.

- (a) Between which two weights do about 68.27% of the packets lie? (1 mark)
- (b) Between which two weights do about 95.44% of the packets lie? (1 mark)
- (c) What do the slides say about the mean, the median and the mode of a normal distribution? (1 mark)

**C14 (5 marks).** The numbers of parcels handled by a small courier branch on 12 days were:

12, 4, 21, 7, 15, 3, 26, 9, 13, 6, 18, 10

Calculate Q1, Q3 and the inter-quartile range. Show the position of each quartile.

**C15 (4 marks).** The numbers of new members who joined a club in each of five weeks were 12, 15, 9, 14, 10. Calculate the sample variance and the sample standard deviation.

### Answers — Section C

**C1.**
1. (i) "One or more pages are missing." (1)
2. (ii) "The questionnaire is received after the pre-established cut-off date" (31 October). (1)
3. (iii) "The questionnaire is answered by someone who does not qualify for participation": the survey is for adult card holders. (1)
4. (iv) "The pattern of responses may indicate that the respondent did not understand or follow the instructions." (1)
5. Any two of the three treatments, one mark each:
   - Returning to the field: the questionnaire goes back to the field, "where the interviewers recontact the respondents". (1)
   - Assigning missing values: "if returning the questionnaires to the field is not feasible", the editor marks the bad answers as missing. (1)
   - Discarding unsatisfactory respondents: the respondent with unsatisfactory responses is "simply discarded".

The two reasons that this case does not use: parts of the questionnaire are incomplete; the responses show little variance. Note part: Part 1.

**C2.**
1. Data cleaning is "thorough and extensive checks for consistency and treatment of missing responses or values". In plain words: look for answers that do not fit together and decide what to do with gaps. (1)
2. Statistically adjusting the data is "the transformation of data to create new variables or the modification of existing variables", so that they fit the objectives of the study and make the analysis easier. (1)
3. The two slide examples of adjustment are "standardization and re-coding". (1)

In plain words: cleaning repairs the data. Adjusting changes the form of the data. Note part: Part 1.

**C3.**
1. Stratified random sampling. (1)
2. There are clearly homogeneous groups: "elements in each stratum are homogeneous; strata are different". Each plan is one stratum. (1)
3. A random sample is taken in EACH stratum, so every plan is included and a representative sample is obtained. (1)
4. Population proportions: Basic 3,000/6,000 = 50%; Plus 2,100/6,000 = 35%; Premium 900/6,000 = 15%. (1)
5. Sample of 400: Basic 200, Plus 140, Premium 60. Check: 200 + 140 + 60 = 400. (1)

Why not cluster sampling: the plans are different from each other, so a few plans cannot stand for all plans. Note part: Part 2.

**C4.**
1. (i) Convenience sampling, non-probability. The respondents "happen to be in the right place at the right time". (1)
2. (ii) Simple random sampling, probability. Each customer "has an equal probability of being selected". (1)
3. (iii) Quota sampling, non-probability. Quotas are set for each subgroup, but the people inside a subgroup are not chosen at random. (1)
4. (iv) Purposive judgment sampling, non-probability. The sample is selected "based on researcher's/interviewer's judgment". (1)

Each mark needs both the method and the family. Note part: Part 2.

**C5.** One strength and one weakness for each method. Any one item from each list earns the mark.
1. Convenience, strength: least expensive / least time-consuming / most convenient. (1)
2. Convenience, weakness: selection bias / sample not representative / not recommended for descriptive or causal research. (1)
3. Quota, strength: the sample can be controlled for certain characteristics. (1)
4. Quota, weakness: selection bias / no assurance of representativeness. (1)
5. Simple random, strength: easily understood / results projectable. (1)
6. Simple random, weakness: difficult to construct the sampling frame / expensive / lower precision / no assurance of representativeness. (1)

The other five methods, for your cheat sheet:

| Method | Strengths | Weaknesses |
|---|---|---|
| Judgmental | Low cost; convenient; not time-consuming | No generalization; subjective |
| Snowball | Can estimate rare characteristics | Time-consuming |
| Systematic | Can increase representativeness; easier to implement than SRS; sampling frame not needed | Can decrease representativeness |
| Stratified | Includes all important subpopulations; precision | Difficult to select relevant stratification variables; not feasible to stratify on many variables; expensive |
| Cluster | Easy to implement; cost-effective | Imprecise; difficult to compute and interpret results |

Note part: Part 2, strengths and weaknesses table.

**C6.**
1. (a) 56% ± 9.8% → from 46.2% to 65.8%. (1)
2. (b) 56% ± 3.1% → from 52.9% to 59.1%. (1)
3. (c) Only in the sample of 1,000. The range for the sample of 100 includes values below 50%. This shows that "the larger a probability sample is, the more accurate it is (less sample error)". (1)
4. (d) From 1,000 to 10,000 interviews the margin falls only from ±3.1% to ±1.0% (2.1 points), for ten times as many interviews. The sample size is the client's desired accuracy balanced against the cost of data collection. (1)

Note part: Part 2, sample size and accuracy.

**C7.** One mark for each item (level and type both correct).
1. (a) Ordinal; N/A. The sizes are ordered categories, but the gaps are not measured. (1)
2. (b) Ratio; discrete. Cards are counted. Zero means no card. (1)
3. (c) Nominal; N/A. Brands are only names with no order. (1)
4. (d) Ratio; continuous. Volume is measured. Zero litres means no petrol, and 40 litres is twice 20 litres. (1)
5. (e) Interval; continuous. Temperature is measured. 0 °C does not mean "no temperature", so ratios have no meaning. (1)

Rule: nominal and ordinal data are qualitative, so discrete or continuous is not applicable. Note part: Part 3.

**C8.**
1. (a) Coding gives one code to each possible response, for example 0 = Male and 1 = Female. "Male" and "M" then get the same code. The slide says coding "can make data more consistent" and "will avoid such inconsistencies". (1)
2. (b) EDUCATION is an ordinal variable. Here "data has an inherent order but coding does not follow that order", which is "NOT appropriate coding for an ordinal categorical variable". (1)
3. (b) Appropriate coding: 0 = Primary school, 1 = Secondary school, 2 = University, 3 = Graduate school. The exact reverse order is also accepted. (1)
4. (c) A data dictionary. "As long as it is clear how the data are coded, either is fine." (1)

Note part: Part 3, coding.

**C9.**
1. (i) is time series data: the values of one shop are "recorded in a 'regular' successive interval of time" (every day for 90 days). (1)
2. (ii) is cross-sectional data: the values of many shops are "measured at the same or approximately the same point of time" (one day). (1)

Quick test: one thing over time → time series. Many things at one time → cross-sectional. Note part: Part 3, other types.

**C10.**
1. Population: all 90,000 loyalty-card members of Brew & Co. ("all items of interest"). (1)
2. Sample: the 250 randomly selected members ("a portion of a population"). (1)
3. HKD 50 is a parameter. It is the (believed) mean of ALL members, a summary measure of the population. (1)
4. HKD 46.80 is a statistic. It is the mean of the 250 members, a summary measure of the sample. (1)
5. Inferential statistics. She uses the statistic of a sample to make a judgment about the parameter of the population. This is "generalization of data in a wider scope". (1)

Memory hook: Parameter goes with Population. Statistic goes with Sample. This case copies the shuttlecock activity: the claimed value is the parameter, the measured value is the statistic. Note part: Part 5.

**C11.** Sort first: 2, 3, 4, 4, 4, 5, 6, 8, 9, 15 (n = 10).
1. Mean = 60 ÷ 10 = **6.00**. (1)
2. Median: n is even, so take the average of the 5th and 6th values = (4 + 5) ÷ 2 = **4.50**. (1)
3. Mode = **4** (it occurs three times). (1)
4. Mode (4) < median (4.5) < mean (6): the distribution is positively skewed (skewed to the right). The value 15 pulls the mean up. (1)

Note part: Parts 6 and 8.

**C12.**
1. Class width = difference between two consecutive lower class limits = 10 − 0 = **10**. (1)
2. Class midpoint of the third class = (20 + 29) ÷ 2 = **24.5**. (1)
3. Relative frequency = frequency ÷ 50: 0.16, 0.28, 0.32, 0.18, 0.06. They add up to 1.00. (1)
4. Cumulative frequency (running total): 8, 22, 38, 47, 50. The last value equals n. (1)
5. 30 GB or more = the last two classes = 9 + 3 = 12 customers. 12 ÷ 50 = **0.24** (24%). Or 1 − 38/50 = 0.24. (1)

| Class (GB) | Frequency | Relative frequency | Cumulative frequency |
|---|---|---|---|
| 0–9 | 8 | 0.16 | 8 |
| 10–19 | 14 | 0.28 | 22 |
| 20–29 | 16 | 0.32 | 38 |
| 30–39 | 9 | 0.18 | 47 |
| 40–49 | 3 | 0.06 | 50 |
| Total | 50 | 1.00 | |

Note part: Part 7.

**C13.**
1. (a) One standard deviation either side of the mean: 250 − 4 = **246 g** to 250 + 4 = **254 g**. (1)
2. (b) Two standard deviations either side: 250 − 8 = **242 g** to 250 + 8 = **258 g**. (1)
3. (c) "The mean, mode, median should all have similar values": in a normal distribution they "should coincide". (1)

Note part: Part 8.

**C14.** Sort first: 3, 4, 6, 7, 9, 10, 12, 13, 15, 18, 21, 26 (n = 12).
1. Position of Q1 = (12 + 1)/4 = 3.25th. (1)
2. Not a whole number, so Q1 = average of the 3rd and 4th values = (6 + 7) ÷ 2 = **6.5**. (1)
3. Position of Q3 = 3(12 + 1)/4 = 9.75th. (1)
4. Q3 = average of the 9th and 10th values = (15 + 18) ÷ 2 = **16.5**. (1)
5. IQR = Q3 − Q1 = 16.5 − 6.5 = **10**. (1)

Check with the median: position (12 + 1)/2 = 6.5th → (10 + 12) ÷ 2 = 11, which lies between Q1 and Q3. Note part: Part 9.

**C15.**
1. Mean = (12 + 15 + 9 + 14 + 10) ÷ 5 = 60 ÷ 5 = 12. (1)
2. Deviations from the mean: 0, 3, −3, 2, −2. Squares: 0, 9, 9, 4, 4. Sum of squares = 26. (1)
3. Sample variance s² = 26 ÷ (5 − 1) = **6.50**. (1)
4. Sample standard deviation s = √6.50 = **2.55**. (1)

Warning: dividing by n = 5 gives 5.20. That is wrong here. The slides only use the sample variance with n − 1. Note part: Part 9.

## Section D — Long questions (4 questions, 8–15 marks each)

**D1 (14 marks).** HarbourFresh is a supermarket chain in Hong Kong with 480,000 loyalty-card members. It wants to measure how satisfied the members are. The marketing team has the full member list (name, card number, e-mail address). The budget allows 1,000 interviews.

- (a) Before any data are collected, the team writes a preliminary plan of data analysis. State the four tasks of this plan. (4 marks)
- (b) Identify the population, the sample frame and the sample unit in this case. (3 marks)
- (c) The team uses systematic random sampling on the member list. (4 marks)
  - (i) Calculate the skip interval.
  - (ii) The random starting point is 137. List the first three members selected.
  - (iii) Give one strength and one weakness of systematic sampling from the slides.
- (d) The survey finds that 72% of the sample are satisfied. The slide table gives a margin of sample error of ±3.1% for a sample of 1,000. (3 marks)
  - (i) State the range for all members.
  - (ii) A manager says: "We have 480,000 members, so 1,000 interviews cannot be accurate." Answer the manager with two points from the slides.

**D2 (12 marks).** HK Easy Bank studies how its customers use the mobile app. The numbers of app log-ins last month for a sample of 25 customers were:

```
 3   27   14    8   35   21   12   46   19    5
24   16   31    9   22   13   28   41   17    6
25   11   33   18   23
```

- (a) For each variable in the bank's customer file, state the level of measurement and whether the data are discrete, continuous or not applicable (N/A). (4 marks)
  - (i) Type of account (savings, current, time deposit)
  - (ii) Number of app log-ins in a month
  - (iii) Time spent in the app in one session, in minutes
  - (iv) Risk attitude of the customer (conservative, balanced, aggressive)
- (b) Complete a table for the 25 values above with the classes 0–9, 10–19, 20–29, 30–39 and 40–49. Show the frequency, the relative frequency and the cumulative frequency. (4 marks)
- (c) Describe how to sketch the cumulative frequency chart for this table. (2 marks)
- (d) (i) How many customers logged in fewer than 20 times? (ii) What proportion of the customers logged in 30 times or more? (2 marks)

**D3 (15 marks).** RideNow is a ride-hailing app. It recorded the number of rides booked last month by a random sample of 11 users:

9, 6, 27, 12, 6, 14, 5, 17, 8, 6, 11

- (a) Calculate the mean, the median and the mode. (3 marks)
- (b) Calculate Q1, Q3 and the inter-quartile range. (3 marks)
- (c) Calculate the sample variance and the sample standard deviation. (4 marks)
- (d) Describe the shape of the distribution. Which measure of central tendency best represents a typical user? Explain. (3 marks)
- (e) In a second city the mean is also 11 rides, but the standard deviation is 2.10 rides. Compare the two cities. (2 marks)

**D4 (14 marks).** CityLink is a Hong Kong telecom company. It wants to build a machine-learning (ML) model that predicts which customers will leave. The customer table has these variables:

- GENDER, typed by shop staff as "Male", "Female", "M" or "F"
- PLAN: Basic, Standard, Premium, Unlimited (from the cheapest to the most expensive)
- DISTRICT: one of the 18 districts of Hong Kong

CityLink also keeps network logs. There are billions of records. New records arrive every second. The records are text, numbers and video.

- (a) Explain why the categorical variables must be coded before the model is built, and what problem coding solves for GENDER. (2 marks)
- (b) Recommend an encoding method for PLAN and one for DISTRICT. Give a reason for each. (4 marks)
- (c) How many columns represent DISTRICT after your encoding? State two disadvantages of this encoding from the slides. (3 marks)
- (d) Name the three characteristics of big data. Match each one to a fact about the network logs. (3 marks)
- (e) Name the Hadoop technology that CityLink can use to store the logs, and the paradigm it can use to process them. Say briefly how each one works. (2 marks)

### Answers — Section D

**D1.** Mark split: (a) 4 · (b) 3 · (c) 4 · (d) 3 = 14.

(a) Four tasks, one mark each:
1. Define objectives and stakeholders: "clarify project goals and identify who will use or be affected by the data". (1)
2. Assess data needs and sources: what data is required, where it can be obtained, and any access issues. (1)
3. Plan sampling strategy: decide if sampling is needed, which sampling method to use, and how to make the sample represent the population. (1)
4. Resource and timeline planning: estimate the resources, set a timeline and anticipate potential challenges. (1)

(b) One mark each:
1. Population: all 480,000 loyalty-card members ("the entire group under study as defined by research objectives"). (1)
2. Sample frame: the member list ("a master list of the entire population"). (1)
3. Sample unit: one member ("the basic level of investigation"). (1)

(c)
1. (i) Skip interval = target population size ÷ sample size = 480,000 ÷ 1,000 = **480**. (1)
2. (ii) Members **137, 617 and 1,097** (137, then 137 + 480, then 617 + 480). (1)
3. (iii) Strength, any one: it can increase representativeness / it is easier to implement than simple random sampling / a sampling frame is not needed. (1)
4. (iii) Weakness: it can decrease representativeness. (1)

Note for (ii): the random start must be a number between 1 and the skip interval (here 1 to 480). 137 is inside this range.

(d)
1. (i) 72% ± 3.1% → from **68.9% to 75.1%** of all members. (1)
2. (ii) In almost all cases the margin of sample error is independent of the size of the population. It depends on the sample size. (1)
3. (ii) A random sample can be a tiny percent of the population and still have a small margin of sample error. Here 1,000 ÷ 480,000 is only about 0.21% of the members, and the margin is still ±3.1%. (1)

Other points that also earn a mark in (d)(ii): the only perfectly accurate sample is a census; a larger sample would reduce the error, but the accuracy must be balanced against the cost of data collection.

Note parts: Part 1 (preliminary plan) and Part 2 (basic concepts, systematic sampling, sample size).

**D2.** Mark split: (a) 4 · (b) 4 · (c) 2 · (d) 2 = 12.

(a) One mark for each variable (level and type both correct):
1. (i) Nominal; N/A. Account types are names with no order. (1)
2. (ii) Ratio; discrete. Log-ins are counted, and zero means no log-in. (1)
3. (iii) Ratio; continuous. Time is measured. Zero minutes means no time, and 10 minutes is twice 5 minutes. (1)
4. (iv) Ordinal; N/A. The three attitudes can be ranked by the risk taken, but the gaps are not measured. (1)

(b) Tally every value into its class. Cross each value off as you go.

| Class (log-ins) | Values | Frequency | Relative frequency | Cumulative frequency |
|---|---|---|---|---|
| 0–9 | 3, 8, 5, 9, 6 | 5 | 5/25 = 0.20 | 5 |
| 10–19 | 14, 12, 19, 16, 13, 17, 11, 18 | 8 | 8/25 = 0.32 | 13 |
| 20–29 | 27, 21, 24, 22, 28, 25, 23 | 7 | 7/25 = 0.28 | 20 |
| 30–39 | 35, 31, 33 | 3 | 3/25 = 0.12 | 23 |
| 40–49 | 46, 41 | 2 | 2/25 = 0.08 | 25 |
| Total | | 25 | 1.00 | |

Marks: the frequency column 5, 8, 7, 3, 2 (2); the relative frequency column (1); the cumulative frequency column (1). Checks: the frequencies add up to 25; the relative frequencies add up to 1.00; the last cumulative frequency equals n = 25.

(c)
1. Put the number of log-ins on the x-axis (upper class limits 9, 19, 29, 39, 49) and the cumulative frequency on the y-axis. Plot the points (9, 5), (19, 13), (29, 20), (39, 23), (49, 25). (1)
2. Join the points with straight lines and start the line at 0 on the left. Label both axes and give a title. The line never goes down, and it ends at 25. (1)

A cumulative bar chart with the same heights is also accepted as a "chart".

(d)
1. (i) Fewer than 20 log-ins = cumulative frequency of the class 10–19 = **13 customers**. (1)
2. (ii) 30 or more = 3 + 2 = 5 customers. 5 ÷ 25 = **0.20** (20%). Or 1 − 20/25. (1)

Note parts: Part 3 (levels of measurement) and Part 7 (frequency distributions).

**D3.** Mark split: (a) 3 · (b) 3 · (c) 4 · (d) 3 · (e) 2 = 15.

Sort first: 5, 6, 6, 6, 8, 9, 11, 12, 14, 17, 27 (n = 11).

(a)
1. Mean = Σx ÷ n = 121 ÷ 11 = **11.00** rides. (1)
2. Median: position (11 + 1)/2 = 6th value = **9** rides. (1)
3. Mode = **6** rides (it occurs three times). (1)

(b)
1. Q1: position (11 + 1)/4 = 3rd value = **6**. (1)
2. Q3: position 3(11 + 1)/4 = 9th value = **14**. (1)
3. IQR = Q3 − Q1 = 14 − 6 = **8**. (1)

(c)

| x | 5 | 6 | 6 | 6 | 8 | 9 | 11 | 12 | 14 | 17 | 27 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| x − 11 | −6 | −5 | −5 | −5 | −3 | −2 | 0 | 1 | 3 | 6 | 16 |
| (x − 11)² | 36 | 25 | 25 | 25 | 9 | 4 | 0 | 1 | 9 | 36 | 256 |

1. Σ(x − x̄)² = 36 + 25 + 25 + 25 + 9 + 4 + 0 + 1 + 9 + 36 + 256 = 426. (2)
2. Sample variance s² = 426 ÷ (11 − 1) = **42.60**. (1)
3. Sample standard deviation s = √42.60 = **6.53** rides. (1)

Shortcut for step 1: Σx² = 1,757, so Σ(x − x̄)² = Σx² − (Σx)²/n = 1,757 − 121²/11 = 1,757 − 1,331 = 426. On a calculator, read sx (σn−1), not σx (σn). Dividing by n gives 6.22, which is wrong here.

(d)
1. Mode (6) < median (9) < mean (11): the distribution is positively skewed (skewed to the right). (1)
2. The long tail is on the right. The user with 27 rides pulls the mean up: "with small samples a single outlier value can skew the average". (1)
3. The median (9 rides) best represents a typical user, because the median "is not affected by any extreme observations". (1)

(e)
1. The centre is the same, but the spread is different. The standard deviation here is 6.53 rides and in the second city 2.10 rides. The numbers of rides vary much more here. In the second city most users are close to 11 rides. (1)
2. "Measures of central location fail to tell the whole story about the distribution of a given data set." You need a measure of variability, such as the standard deviation, next to the mean. (1)

If the paper also asks for these (the 2024-25 paper did; they are not on this year's slides): range = 27 − 5 = 22; midrange = (5 + 27) ÷ 2 = 16; modality = unimodal, because there is one mode.

Note parts: Part 6, Part 8 and Part 9.

**D4.** Mark split: (a) 2 · (b) 4 · (c) 3 · (d) 3 · (e) 2 = 14.

(a)
1. ML models "only take numerical data". So "it is important to convert categorical data (i.e. Label) into numerical ones". (1)
2. Coding "can make data more consistent". "Male" and "M" get one code, "Female" and "F" get another code, so the four spellings become two values. (1)

(b)
1. PLAN: ordinal (label) encoding, for example 0 = Basic, 1 = Standard, 2 = Premium, 3 = Unlimited. (1)
2. Reason: PLAN is an ordinal variable. The numbering should reflect the order of the levels. (1)
3. DISTRICT: one-hot encoding. (1)
4. Reason: DISTRICT is a nominal variable. With ordinal encoding the numbers 0–17 have an order, "which may confuse ML models". One-hot encoding helps "to avoid the problem of ordinality". (1)

(c)
1. 18 columns: one 0/1 column for each district. Each customer's row has one 1 and seventeen 0s. (1)
2. Increased dimensionality: "a separate column is created for each category". This "can make the model more complex and slow to train and easily overfit if sample size is small". (1)
3. Sparse data and large data size: "the encoding has large number of 0". (1)

(d) The slide names the three characteristics: volume, velocity, variety. One mark for each characteristic with its fact:
1. Volume: there are billions of records. (1)
2. Velocity: new records arrive every second. (1)
3. Variety: the records are text, numbers and video. The slide also says that big data comes in structured and unstructured forms. (1)

**(extra, not on the slides)** The slides only list the three words. The plain meanings used here are: volume = how much data, velocity = how fast the data arrive, variety = how many different kinds of data.

(e)
1. Storing: Hadoop Distributed File System (HDFS). The data are stored "in chunks on different machines connected by a network", and HDFS keeps "a copy or two" of each chunk in different locations. This replaces one extremely expensive storage solution. (1)
2. Processing: the MapReduce programming paradigm. The data sets are processed "with a parallel distributed algorithm on a cluster". This replaces one powerful computer. (1)

Definition to add if the question asks for it: "Big Data refers to data that cannot be stored in a single storage unit."

Note parts: Part 3 (coding and encoding) and Part 4 (big data).

## Section E — Understand it, do not just memorise it (6 questions)

**E1.** Stratified sampling takes people from EVERY stratum. Cluster sampling takes only a FEW clusters. Why is each rule sensible? What goes wrong if a chain uses cluster sampling when its stores have very different customers?

**E2.** A client says: "Our city has 7 million people, so a sample of 1,000 is far too small. We need at least 10%." Why is this wrong? Why do firms seldom pay for 10,000 interviews?

**E3.** What would happen if CityLink (question D4) encoded DISTRICT with one number from 0 to 17 and did not use one-hot encoding? Why not use one-hot encoding for every variable, PLAN included? Which later lecture needs this step?

**E4.** Why can you say "a 100-dollar book costs twice as much as a 50-dollar book", but not "20 °C is twice as hot as 10 °C"? What does this tell you about interval data and ratio data?

**E5.** Five shops sold 18, 19, 20, 21 and 22 units. Then the last figure is corrected to 72. What happens to the mean, the median and the range? What does this teach you about choosing a measure?

**E6.** How does lecture BI2 prepare you for lecture BI3 (Hypothesis Testing and A/B Testing)? Give three links.

### Answers — Section E

**E1.** In stratified sampling the strata are different from each other, and the people inside one stratum are alike. If you leave out a stratum, one whole type of person is missing, so you must take a random sample from EACH stratum. In cluster sampling it is the other way round: each cluster is mixed inside (heterogeneous) and looks like the other clusters, so each one "represents the population". A few clusters are then enough, and you "save time and cost". If the stores have very different customers, this assumption fails: the few chosen stores do not represent the others, and the slides already list "imprecise" as a weakness of cluster sampling. In that case, treat the store types as strata and sample from every type.

**E2.** The client mixes up the size of the population with the size of the sample. The axioms say that the margin of sample error is, in almost all cases, independent of the size of the population. A random sample of 1,000 has about ±3.1% for a city of 7 million and also for a customer base of 480,000. "Sample 10% of the population" is the arbitrary percent rule of thumb, which the slides call unscientific. A bigger sample helps less and less: from 100 to 1,000 the margin falls by 6.7 points (±9.8% to ±3.1%), but from 1,000 to 10,000 it falls by only 2.1 points (±3.1% to ±1.0%) for ten times as many interviews. So the sample size is the client's desired accuracy balanced against the cost of data collection.

**E3.** The codes 0–17 have an order and a size. The model would treat district 17 as "more" than district 2, but districts have no order, so the slides say this "may confuse ML models". One-hot encoding removes the false order, but it costs columns: 18 for DISTRICT alone, filled mostly with 0. With many such variables and few customers, the model becomes complex, slow to train and easily overfits. PLAN has a real order, and the slides want the numbering to reflect it, so one ordinal column is enough and the extra columns are not needed. Link to BI4 (Data Mining 1): the regression and classification models there take numbers as input, and the BI4 note warns that logistic regression may overfit when there are fewer observations than features, which is the same danger.

**E4.** "Twice as much" only makes sense when zero means that "none of the quantity is present". A price of 0 dollars means no cost, so a 100-dollar book really costs twice as much as a 50-dollar book: price is ratio data. 0 °C is only a point on the scale and does not mean "no temperature", so 20 °C is not twice as hot as 10 °C. For temperature in °C only the difference (10 degrees) is meaningful, so it is interval data, and calendar years work the same way. In the exam, ask "does zero mean none?": yes gives ratio, no gives interval.

**E5.** Before the correction the mean is 20, the median is 20 and the range is 4; after it the mean is 30, the median is still 20 and the range is 54. The mean uses every value, so one extreme value moves it a lot: "with small samples a single outlier value can skew the average". The median only looks at the middle position, so it does not move: it "is not affected by any extreme observations". The range uses only the two end values, so it jumps, and it still says nothing about the values in between. After the correction the mean (30) is above the median (20): the mean has moved towards the long right tail, which is the sign of a positively skewed distribution. Lesson: when there is an extreme value, report the median as the typical value, and do not describe the spread with the range alone.

**E6.** BI2 describes a sample. BI3 uses that sample to judge the population, which is inferential statistics: "hypothesis testing (p-value)" already stands on the BI2 overview slide. First link, sampling: BI3 says that "we usually research only a sample" and needs a probability sample to generalise, and the BI2 slide says that a sample chosen by "an appropriate randomization process" is "representative of the population". Second link, the statistics: the t formulas of BI3 are built from BI2 numbers, namely the sample mean x̄, the sample standard deviation s (with n − 1) and the sample size n, for example t = (x̄ − μ) / (s / √n). Third link, the normal distribution: the BI2 slide calls it "the basis on which parametric statistical tests such as t-test, anova and linear correlation operate". So a wrong mean or standard deviation in BI2 gives a wrong t value in BI3.

## The ten most likely questions from this bank

| Rank | Question (e.g. C4) | Why it is likely |
|---|---|---|
| 1 | D2 | It has the same form as the 2025-26 final Q21 (10 marks): level of measurement with discrete or continuous, then a frequency, relative frequency and cumulative frequency table, then the cumulative chart. |
| 2 | D3 | It has the same form as the 2024-25 final Q23 (15 marks): mean, median, mode, quartiles, variance and standard deviation of one data set. |
| 3 | C7 | Classifying items by level of measurement was 4 marks in the 2025-26 final, and data types are a usual MCQ topic. |
| 4 | C14 | Q1 and Q3 were asked in 2024-25. The positions (n + 1)/4 and 3(n + 1)/4 and the averaging rule are the steps where marks are lost. |
| 5 | C15 | The sample variance with n − 1 and the standard deviation were asked in 2024-25. |
| 6 | C12 | Relative frequency and cumulative frequency from a class table were asked in 2025-26. |
| 7 | C4 | "Which sampling method fits this situation" is the usual MCQ and short-question style. Past papers had MCQs on sampling. |
| 8 | D4 | Ordinal encoding against one-hot encoding, with the two disadvantages, is a ready 4-mark question. The big data part gives easy definition marks. |
| 9 | C10 | Population, sample, parameter and statistic: the slides give two worked cases (Green Phone and the shuttlecocks), so the topic is clearly examinable. |
| 10 | C3 | Stratified against cluster and quota sampling is the classic trap, and the allocation needs only a one-step calculation. |

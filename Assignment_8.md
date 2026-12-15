# Assignment 8: Numerical Problems on p-value, t-value and chi-square test

## Course: Data Science and Analytics

---

## 1. Two-Sample (Independent) t-Test

### Problem Statement

Consider the following two independent groups:

- **Group 1:** 10, 12, 14, 15, 16
- **Group 2:** 11, 12, 13, 14, 15

Test whether the means of the two groups are significantly different at the 5% significance level, assuming equal variances.

### Step 1: State the Hypotheses

- **Null Hypothesis ($H_0$):** The two population means are equal.

$$H_0: \mu_1 = \mu_2$$

- **Alternative Hypothesis ($H_1$):** The two population means are different.

$$H_1: \mu_1 \neq \mu_2$$

Significance level:

$$\alpha = 0.05$$

### Step 2: Calculate the Sample Means

The formula for the sample mean is:

$$\bar{x} = \frac{\sum x}{n}$$

**Group 1:**

$$\bar{x}\_1 = \frac{10+12+14+15+16}{5}$$

$$\bar{x}\_1 = \frac{67}{5} = 13.4$$

**Group 2:**

$$\bar{x}\_2 = \frac{11+12+13+14+15}{5}$$

$$\bar{x}\_2 = \frac{65}{5} = 13.0$$

### Step 3: Calculate the Sample Variances

The sample variance formula is:

$$s^2 = \frac{\sum (x-\bar{x})^2}{n-1}$$

**Group 1:**

|       $x$ | $x-\bar{x}\_1$ | $(x-\bar{x}\_1)^2$ |
| --------: | -------------: | -----------------: |
|        10 |           -3.4 |              11.56 |
|        12 |           -1.4 |               1.96 |
|        14 |            0.6 |               0.36 |
|        15 |            1.6 |               2.56 |
|        16 |            2.6 |               6.76 |
| **Total** |                |          **23.20** |

$$s_1^2 = \frac{23.2}{5-1}$$

$$s_1^2 = \frac{23.2}{4} = 5.8$$

**Group 2:**

|       $x$ | $x-\bar{x}\_2$ | $(x-\bar{x}\_2)^2$ |
| --------: | -------------: | -----------------: |
|        11 |             -2 |                  4 |
|        12 |             -1 |                  1 |
|        13 |              0 |                  0 |
|        14 |              1 |                  1 |
|        15 |              2 |                  4 |
| **Total** |                |             **10** |

$$s_2^2 = \frac{10}{5-1}$$

$$s_2^2 = \frac{10}{4} = 2.5$$

### Step 4: Calculate the Pooled Variance

Since both groups are assumed to have equal variances, the pooled variance is calculated as:

$$s_p^2 = \frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}$$

Substituting the values:

$$s_p^2 = \frac{(5-1)(5.8)+(5-1)(2.5)}{5+5-2}$$

$$s_p^2 = \frac{23.2+10}{8}$$

$$s_p^2 = \frac{33.2}{8} = 4.15$$

### Step 5: Calculate the t-Statistic

The two-sample pooled t-test formula is:

$$t = \frac{\bar{x}\_1-\bar{x}\_2}{\sqrt{s_p^2\left(\frac{1}{n_1}+\frac{1}{n_2}\right)}}$$

Substituting the values:

$$t = \frac{13.4-13.0}{\sqrt{4.15\left(\frac{1}{5}+\frac{1}{5}\right)}}$$

$$t = \frac{0.4}{\sqrt{4.15 \times 0.4}}$$

$$t = \frac{0.4}{\sqrt{1.66}}$$

$$t = \frac{0.4}{1.2884}$$

$$t = 0.3105$$

Degrees of freedom:

$$df = n_1+n_2-2$$

$$df = 5+5-2 = 8$$

### Step 6: Determine the p-Value and Critical Value

For a two-tailed test:

$$p = 2 \times P(t_8 > 0.3105)$$

$$p = 0.764$$

At the 5% significance level with 8 degrees of freedom:

$$t\_{0.025,8} = 2.306$$

### Step 7: Decision

Since:

$$p = 0.764 > 0.05$$

We fail to reject the null hypothesis ($H_0$).

### Conclusion

There is no statistically significant difference between the means of the two groups at the 5% significance level.

---

## 2. One-Proportion z-Test

### Problem Statement

A coin is flipped 100 times, and it produces 58 heads. Test whether the coin is fair, assuming the expected probability of getting heads is 0.5, at the 5% significance level.

### Step 1: State the Hypotheses

- **Null Hypothesis ($H_0$):** The coin is fair.

$$H_0: p = 0.5$$

- **Alternative Hypothesis ($H_1$):** The coin is not fair.

$$H_1: p \neq 0.5$$

Significance level:

$$\alpha = 0.05$$

### Step 2: Calculate the Sample Proportion

Given:

- Number of coin flips ($n$) = 100
- Number of heads = 58
- Hypothesized proportion ($p_0$) = 0.5

The sample proportion is:

$$\hat{p} = \frac{\text{Number of heads}}{\text{Total flips}}$$

$$\hat{p} = \frac{58}{100} = 0.58$$

### Step 3: Calculate the Standard Error

The standard error formula is:

$$SE = \sqrt{\frac{p_0(1-p_0)}{n}}$$

Substituting the values:

$$SE = \sqrt{\frac{0.5(1-0.5)}{100}}$$

$$SE = \sqrt{\frac{0.5 \times 0.5}{100}}$$

$$SE = \sqrt{0.0025}$$

$$SE = 0.05$$

### Step 4: Calculate the z-Statistic

The one-proportion z-test formula is:

$$z = \frac{\hat{p}-p_0}{SE}$$

Substituting the values:

$$z = \frac{0.58-0.5}{0.05}$$

$$z = \frac{0.08}{0.05}$$

$$z = 1.6$$

### Step 5: Calculate the p-Value

For a two-tailed test:

$$p\text{-value} = 2 \times P(Z>1.6)$$

$$p\text{-value} = 2 \times 0.0548$$

$$p\text{-value} = 0.1096$$

The critical z-value at the 5% significance level is:

$$z\_{0.025} = 1.96$$

### Step 6: Decision

Since:

$$p = 0.1096 > 0.05$$

And:

$$|z| = 1.6 < 1.96$$

We fail to reject the null hypothesis ($H_0$).

### Conclusion

There is insufficient statistical evidence to conclude that the coin is biased. Therefore, the coin can be considered fair based on the given sample.

---

## 3. One-Sample t-Value

### Problem Statement

A sample of 25 observations has a sample mean of 8 and a standard deviation of 5. Calculate the t-value for testing the following null hypothesis:

$$H_0: \mu = 10$$

### Given Data

- Sample size ($n$) = 25
- Sample mean ($\bar{x}$) = 8
- Sample standard deviation ($s$) = 5
- Hypothesized population mean ($\mu_0$) = 10

### Step 1: Apply the One-Sample t-Test Formula

The formula is:

$$t = \frac{\bar{x}-\mu_0}{s/\sqrt{n}}$$

Substituting the given values:

$$t = \frac{8-10}{5/\sqrt{25}}$$

$$t = \frac{-2}{5/5}$$

$$t = \frac{-2}{1}$$

$$t = -2$$

### Step 2: Calculate the Degrees of Freedom

$$df = n-1$$

$$df = 25-1 = 24$$

### Step 3: Determine the Critical Value and p-Value

For a two-tailed test at the 5% significance level with 24 degrees of freedom:

$$t\_{0.025,24} = 2.064$$

Approximate p-value:

$$p \approx 0.057$$

### Step 4: Decision

Since:

$$|t| = 2 < 2.064$$

And:

$$p = 0.057 > 0.05$$

We fail to reject the null hypothesis ($H_0$).

### Conclusion

The calculated t-value is -2. Since the result is not statistically significant at the 5% level, there is insufficient evidence to reject the null hypothesis.

---

## 4. Two-Sample t-Value (Pooled)

### Problem Statement

Two independent samples have the following information:

**Sample 1:**

- Sample size ($n_1$) = 10
- Sample mean ($\bar{x}\_1$) = 50
- Sample standard deviation ($s_1$) = 5

**Sample 2:**

- Sample size ($n_2$) = 12
- Sample mean ($\bar{x}\_2$) = 55
- Sample standard deviation ($s_2$) = 6

Calculate the pooled two-sample t-value.

### Step 1: Calculate the Pooled Variance

The pooled variance formula is:

$$s_p^2 = \frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}$$

Substituting the values:

$$s_p^2 = \frac{(10-1)(5^2)+(12-1)(6^2)}{10+12-2}$$

$$s_p^2 = \frac{9(25)+11(36)}{20}$$

$$s_p^2 = \frac{225+396}{20}$$

$$s_p^2 = \frac{621}{20}$$

$$s_p^2 = 31.05$$

### Step 2: Calculate the t-Statistic

The pooled two-sample t-test formula is:

$$t = \frac{\bar{x}\_1-\bar{x}\_2}{\sqrt{s_p^2\left(\frac{1}{n_1}+\frac{1}{n_2}\right)}}$$

Substituting the values:

$$t = \frac{50-55}{\sqrt{31.05\left(\frac{1}{10}+\frac{1}{12}\right)}}$$

$$t = \frac{-5}{\sqrt{31.05(0.1+0.0833)}}$$

$$t = \frac{-5}{\sqrt{5.6925}}$$

$$t = \frac{-5}{2.3859}$$

$$t \approx -2.096$$

### Step 3: Calculate the Degrees of Freedom

$$df = n_1+n_2-2$$

$$df = 10+12-2 = 20$$

### Step 4: Determine the Critical Value and p-Value

For a two-tailed test at the 5% significance level with 20 degrees of freedom:

$$t\_{0.025,20} = 2.086$$

Approximate p-value:

$$p \approx 0.049$$

### Step 5: Decision

Since:

$$|t| = 2.096 > 2.086$$

And:

$$p = 0.049 < 0.05$$

We reject the null hypothesis ($H_0$).

### Conclusion

The calculated t-value is approximately -2.096. Since the result is statistically significant at the 5% level, there is a significant difference between the two sample means.

---

## 5. Chi-Square Goodness-of-Fit Test (Fair Die)

### Problem Statement

A die is rolled 60 times, and the following outcomes are observed. Test whether the die is fair.

If the die is fair, each of its six faces should appear an equal number of times.

Expected frequency for each face:

$$E = \frac{60}{6} = 10$$

### Step 1: State the Hypotheses

- **Null Hypothesis ($H_0$):** The die is fair.
- **Alternative Hypothesis ($H_1$):** The die is not fair.

### Step 2: Apply the Chi-Square Formula

The chi-square goodness-of-fit formula is:

$$\chi^2 = \sum \frac{(O-E)^2}{E}$$

Where:

- $O$ = Observed frequency
- $E$ = Expected frequency

### Step 3: Calculate the Chi-Square Components

|  Die Face | Observed Frequency ($O$) | Expected Frequency ($E$) | $\frac{(O-E)^2}{E}$ |
| --------: | -----------------------: | -----------------------: | ------------------: |
|         1 |                       10 |                       10 |                   0 |
|         2 |                        8 |                       10 |                 0.4 |
|         3 |                       12 |                       10 |                 0.4 |
|         4 |                       15 |                       10 |                 2.5 |
|         5 |                        7 |                       10 |                 0.9 |
|         6 |                        8 |                       10 |                 0.4 |
| **Total** |                   **60** |                   **60** |             **4.6** |

Therefore:

$$\chi^2 = 0+0.4+0.4+2.5+0.9+0.4$$

$$\chi^2 = 4.6$$

### Step 4: Calculate the Degrees of Freedom

The degrees of freedom formula is:

$$df = k-1$$

Where $k$ represents the number of categories.

$$df = 6-1 = 5$$

### Step 5: Determine the Critical Value and p-Value

At the 5% significance level with 5 degrees of freedom:

$$\chi^2\_{0.05,5} = 11.07$$

Approximate p-value:

$$p \approx 0.467$$

### Step 6: Decision

Since:

$$\chi^2 = 4.6 < 11.07$$

And:

$$p = 0.467 > 0.05$$

We fail to reject the null hypothesis ($H_0$).

### Conclusion

There is insufficient evidence to conclude that the die is unfair. Therefore, the die can be considered fair based on the observed results.

---

## 6. Chi-Square Test of Independence (2 × 2 Table)

### Problem Statement

Test whether two attributes are independent using the following observed frequency table, where the total number of observations is 100.

### Step 1: Construct the Observed Frequency Table

| Attribute        | Category 1 | Category 2 | Row Total |
| ---------------- | ---------: | ---------: | --------: |
| A                |         20 |         30 |        50 |
| B                |         25 |         25 |        50 |
| **Column Total** |     **45** |     **55** |   **100** |

### Step 2: State the Hypotheses

- **Null Hypothesis ($H_0$):** The two attributes are independent.
- **Alternative Hypothesis ($H_1$):** The two attributes are not independent.

### Step 3: Calculate the Expected Frequencies

The expected frequency formula is:

$$E = \frac{\text{Row Total} \times \text{Column Total}}{\text{Grand Total}}$$

**For A and Category 1:**

$$E\_{A1} = \frac{50 \times 45}{100} = 22.5$$

**For A and Category 2:**

$$E\_{A2} = \frac{50 \times 55}{100} = 27.5$$

**For B and Category 1:**

$$E\_{B1} = \frac{50 \times 45}{100} = 22.5$$

**For B and Category 2:**

$$E\_{B2} = \frac{50 \times 55}{100} = 27.5$$

The expected frequency table is:

| Attribute        | Category 1 | Category 2 | Row Total |
| ---------------- | ---------: | ---------: | --------: |
| A                |       22.5 |       27.5 |        50 |
| B                |       22.5 |       27.5 |        50 |
| **Column Total** |     **45** |     **55** |   **100** |

### Step 4: Calculate the Chi-Square Statistic

The formula is:

$$\chi^2 = \sum \frac{(O-E)^2}{E}$$

Calculating each component:

**For A and Category 1:**

$$\frac{(20-22.5)^2}{22.5} = 0.2778$$

**For A and Category 2:**

$$\frac{(30-27.5)^2}{27.5} = 0.2273$$

**For B and Category 1:**

$$\frac{(25-22.5)^2}{22.5} = 0.2778$$

**For B and Category 2:**

$$\frac{(25-27.5)^2}{27.5} = 0.2273$$

The calculation table is:

| Cell          | Observed ($O$) | Expected ($E$) | Chi-Square Component |
| ------------- | -------------: | -------------: | -------------------: |
| A, Category 1 |             20 |           22.5 |               0.2778 |
| A, Category 2 |             30 |           27.5 |               0.2273 |
| B, Category 1 |             25 |           22.5 |               0.2778 |
| B, Category 2 |             25 |           27.5 |               0.2273 |

Adding all components:

$$\chi^2 = 0.2778+0.2273+0.2778+0.2273$$

$$\chi^2 = 1.0101$$

Approximately:

$$\chi^2 = 1.01$$

### Step 5: Calculate the Degrees of Freedom

The formula is:

$$df = (r-1)(c-1)$$

Where:

- $r$ = Number of rows
- $c$ = Number of columns

Substituting the values:

$$df = (2-1)(2-1)$$

$$df = 1$$

### Step 6: Determine the Critical Value and p-Value

At the 5% significance level with 1 degree of freedom:

$$\chi^2\_{0.05,1} = 3.841$$

Approximate p-value:

$$p \approx 0.315$$

### Step 7: Decision

Since:

$$\chi^2 = 1.01 < 3.841$$

And:

$$p = 0.315 > 0.05$$

We fail to reject the null hypothesis ($H_0$).

### Conclusion

There is insufficient evidence to conclude that the two attributes are associated. Therefore, the two attributes can be considered independent.

---

## 7. Chi-Square Goodness-of-Fit Test (Mendel's 9 : 3 : 3 : 1 Ratio)

### Problem Statement

In a genetics experiment, the observed offspring counts are:

$$90,\ 30,\ 40,\ 10$$

The total number of observations is 170.

Test whether the observed data follow the theoretical Mendelian ratio of:

$$9:3:3:1$$

### Step 1: State the Hypotheses

- **Null Hypothesis ($H_0$):** The observed data follow the theoretical ratio of 9 : 3 : 3 : 1.
- **Alternative Hypothesis ($H_1$):** The observed data do not follow the theoretical ratio of 9 : 3 : 3 : 1.

### Step 2: Calculate the Expected Frequencies

Given:

- Total observations ($n$) = 170
- Theoretical ratio = 9 : 3 : 3 : 1
- Sum of ratio values = 16

The expected frequency formula is:

$$E = \frac{\text{Ratio Component}}{\text{Sum of Ratios}} \times n$$

**For the first category:**

$$E_1 = \frac{9}{16} \times 170 = 95.625$$

**For the second category:**

$$E_2 = \frac{3}{16} \times 170 = 31.875$$

**For the third category:**

$$E_3 = \frac{3}{16} \times 170 = 31.875$$

**For the fourth category:**

$$E_4 = \frac{1}{16} \times 170 = 10.625$$

### Step 3: Calculate the Chi-Square Statistic

The chi-square formula is:

$$\chi^2 = \sum \frac{(O-E)^2}{E}$$

The calculation table is:

|  Category | Observed ($O$) | Expected ($E$) | Chi-Square Component |
| --------: | -------------: | -------------: | -------------------: |
|         1 |             90 |         95.625 |                0.331 |
|         2 |             30 |         31.875 |                0.110 |
|         3 |             40 |         31.875 |                2.071 |
|         4 |             10 |         10.625 |                0.037 |
| **Total** |        **170** |        **170** |            **2.549** |

Adding the chi-square components:

$$\chi^2 = 0.331+0.110+2.071+0.037$$

$$\chi^2 = 2.549$$

### Step 4: Calculate the Degrees of Freedom

The degrees of freedom formula is:

$$df = k-1$$

Where $k$ is the number of categories.

$$df = 4-1 = 3$$

### Step 5: Determine the Critical Value and p-Value

At the 5% significance level with 3 degrees of freedom:

$$\chi^2\_{0.05,3} = 7.815$$

Approximate p-value:

$$p \approx 0.466$$

### Step 6: Decision

Since:

$$\chi^2 = 2.549 < 7.815$$

And:

$$p = 0.466 > 0.05$$

We fail to reject the null hypothesis ($H_0$).

### Conclusion

There is insufficient evidence to conclude that the observed offspring counts differ from the theoretical Mendelian ratio. Therefore, the data fit the 9 : 3 : 3 : 1 ratio.

---

# 8. Key Takeaways

## 8.1 p-Value

- The p-value represents the probability of obtaining a result at least as extreme as the observed result, assuming the null hypothesis ($H_0$) is true.
- A small p-value (less than the significance level) provides strong evidence against the null hypothesis.
- The p-value does not represent the probability that the null hypothesis is true.

## 8.2 t-Value

- The t-value measures how many standard errors the sample mean is away from the hypothesized population mean.
- It is commonly used when the population standard deviation ($\sigma$) is unknown, particularly with small samples.
- A larger absolute t-value generally indicates stronger evidence against the null hypothesis.

## 8.3 Chi-Square Statistic

- The chi-square statistic measures the difference between observed and expected frequencies in categorical data.
- It is used in goodness-of-fit tests and tests of independence.
- The chi-square statistic is always greater than or equal to zero.
- A larger chi-square value indicates a greater difference between observed and expected frequencies.

---

# 9. Summary of Hypothesis Testing Methods

| Statistical Test           | Test Statistic                                                        | Degrees of Freedom    | Purpose                                                          |
| -------------------------- | --------------------------------------------------------------------- | --------------------- | ---------------------------------------------------------------- |
| One-Sample t-Test          | $\displaystyle t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}$                    | $n-1$                 | Comparing a sample mean with a fixed population value            |
| Two-Sample t-Test (Pooled) | $\displaystyle t=\frac{\bar{x}\_1-\bar{x}\_2}{s_p\sqrt{1/n_1+1/n_2}}$ | $n_1+n_2-2$           | Comparing the means of two independent groups                    |
| One-Proportion z-Test      | $\displaystyle z=\frac{\hat{p}-p_0}{\sqrt{p_0(1-p_0)/n}}$             | Not applicable        | Comparing a sample proportion with a fixed population proportion |
| Chi-Square Test            | $\displaystyle \chi^2=\sum\frac{(O-E)^2}{E}$                          | $k-1$ or $(r-1)(c-1)$ | Analyzing categorical frequencies                                |

---

# 10. Conclusion

This assignment covers different numerical applications of hypothesis testing, including one-sample and two-sample t-tests, one-proportion z-tests, and chi-square tests.

Through these numerical problems, we learn how to formulate hypotheses, calculate test statistics, determine degrees of freedom, compare p-values and critical values, and make statistical decisions.

These methods help us analyze sample data and determine whether sufficient statistical evidence exists to support or reject a particular claim about a population.

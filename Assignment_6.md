# Assignment 6: Point Biserial Correlation with Numerical Example

## Introduction

Point Biserial Correlation is a statistical technique used to measure the strength and direction of the relationship between a continuous variable and a dichotomous variable (a variable consisting of two distinct categories).

It is a special application of Pearson's correlation coefficient in which the categorical variable is represented using binary values, usually 0 and 1.

The coefficient of point biserial correlation ranges from -1 to +1.

---

## 1. Definition of Point Biserial Correlation

Point Biserial Correlation (\(r\_{pb}\)) is used to determine whether the values of a continuous variable differ between two groups represented by a binary variable.

### Types of Variables Involved

| Variable | Type                                                | Examples                           |
| -------- | --------------------------------------------------- | ---------------------------------- |
| X        | Dichotomous (two categories represented by 0 and 1) | Pass/Fail, Male/Female, Yes/No     |
| Y        | Continuous (numerical measurements)                 | Marks, Height, Salary, Study Hours |

### Real-Life Applications

- Analyzing the relationship between gender (Male/Female) and examination marks.
- Examining the relationship between Pass/Fail status and the number of study hours.
- Studying the association between selection status and aptitude test scores.
- Investigating the relationship between smoking habits and lung capacity.

**Key Concept:** When the average values of the continuous variable are considerably different between the two groups, the correlation tends to be stronger. If both groups have nearly identical averages, the correlation coefficient approaches zero.

---

## 2. Assumptions of Point Biserial Correlation

The following conditions should generally be considered when using point biserial correlation:

1. One variable must be continuous, while the other must consist of exactly two categories.
2. The continuous variable should approximately follow a normal distribution within each group.
3. Both groups should have approximately equal variances.
4. The continuous variable should not contain extreme outliers.
5. All observations must be independent of one another.

---

## 3. Mathematical Formula

The point biserial correlation coefficient is calculated using the following formula:

$$
r_{pb} = \frac{M_1-M_0}{S_y}\sqrt{pq}
$$

### Explanation of Symbols

| Symbol  | Meaning                                                      |
| ------- | ------------------------------------------------------------ |
| \(M_1\) | Mean of the continuous variable for Group 1                  |
| \(M_0\) | Mean of the continuous variable for Group 0                  |
| \(S_y\) | Population standard deviation of all continuous observations |
| \(p\)   | Proportion of observations in Group 1                        |
| \(q\)   | Proportion of observations in Group 0                        |
| \(n_1\) | Total number of observations in Group 1                      |
| \(n_0\) | Total number of observations in Group 0                      |
| \(n\)   | Total number of observations                                 |

The proportions are calculated as:

$$
p = \frac{n_1}{n}
$$

$$
q = \frac{n_0}{n}
$$

The sum of both proportions is always equal to 1:

$$
p+q=1
$$

### Formula for Population Standard Deviation

The overall population standard deviation is calculated using:

$$
S_y = \sqrt{\frac{\sum(Y-\bar{Y})^2}{n}}
$$

Where:

- \(Y\) represents individual observations.
- \(\bar{Y}\) represents the overall mean.
- \(n\) represents the total number of observations.

### Alternative Formula Using Sample Standard Deviation

Point biserial correlation can also be calculated using the sample standard deviation:

$$
r_{pb} = \frac{M_1-M_0}{s_y}\sqrt{\frac{n_1n_0}{n(n-1)}}
$$

Both formulas provide the same correlation coefficient when the corresponding population and sample standard deviations are used.

---

## 4. Steps for Calculation

The following procedure can be followed to calculate point biserial correlation:

1. Represent the two categories using binary values 1 and 0.
2. Calculate the mean of the continuous variable for both groups (\(M_1\) and \(M_0\)).
3. Determine the proportions of both groups (\(p\) and \(q\)).
4. Calculate the overall standard deviation (\(S_y\)) of the continuous variable.
5. Substitute the obtained values into the point biserial correlation formula.
6. Interpret the resulting coefficient to determine the strength and direction of the relationship.

---

## 5. Numerical Example

**Question:** Calculate the point biserial correlation between students who studied and those who did not study based on their examination marks. Consider the following data of 10 students.

### Given Data

| Student | Study Group | Code (X) | Marks (Y) |
| ------- | ----------- | -------- | --------- |
| 1       | Studied     | 1        | 80        |
| 2       | Studied     | 1        | 75        |
| 3       | Studied     | 1        | 85        |
| 4       | Studied     | 1        | 70        |
| 5       | Studied     | 1        | 90        |
| 6       | Not Studied | 0        | 50        |
| 7       | Not Studied | 0        | 55        |
| 8       | Not Studied | 0        | 45        |
| 9       | Not Studied | 0        | 60        |
| 10      | Not Studied | 0        | 40        |

### Step 1: Calculate the Mean of Both Groups

**Mean of Group 1 (Studied):**

$$
M_1 = \frac{80+75+85+70+90}{5}
$$

$$
M_1 = \frac{400}{5}
$$

$$
\boxed{M_1=80}
$$

**Mean of Group 0 (Not Studied):**

$$
M_0 = \frac{50+55+45+60+40}{5}
$$

$$
M_0 = \frac{250}{5}
$$

$$
\boxed{M_0=50}
$$

Therefore, the average marks of students who studied are 80, while the average marks of students who did not study are 50.

### Step 2: Calculate the Proportions (\(p\) and \(q\))

The total number of students is:

$$
n=10
$$

**Proportion of Group 1:**

$$
p = \frac{n_1}{n}
$$

$$
p = \frac{5}{10}
$$

$$
\boxed{p=0.5}
$$

**Proportion of Group 0:**

$$
q = \frac{n_0}{n}
$$

$$
q = \frac{5}{10}
$$

$$
\boxed{q=0.5}
$$

### Step 3: Calculate the Overall Standard Deviation

First, calculate the overall mean of the examination marks:

$$
\bar{Y} = \frac{400+250}{10}
$$

$$
\bar{Y} = \frac{650}{10}
$$

$$
\boxed{\bar{Y}=65}
$$

Now, calculate the deviation of each mark from the overall mean and square the resulting values.

| Marks (\(Y\)) | \(Y-\bar{Y}\) | \((Y-\bar{Y})^2\) |
| ------------- | ------------- | ----------------- |
| 80            | 15            | 225               |
| 75            | 10            | 100               |
| 85            | 20            | 400               |
| 70            | 5             | 25                |
| 90            | 25            | 625               |
| 50            | -15           | 225               |
| 55            | -10           | 100               |
| 45            | -20           | 400               |
| 60            | -5            | 25                |
| 40            | -25           | 625               |
| **Total**     | **0**         | **2750**          |

Using the population standard deviation formula:

$$
S_y = \sqrt{\frac{\sum(Y-\bar{Y})^2}{n}}
$$

Substituting the values:

$$
S_y = \sqrt{\frac{2750}{10}}
$$

$$
S_y = \sqrt{275}
$$

$$
\boxed{S_y=16.583}
$$

### Step 4: Apply the Point Biserial Correlation Formula

The formula is:

$$
r_{pb} = \frac{M_1-M_0}{S_y}\sqrt{pq}
$$

Substituting the calculated values:

$$
r_{pb} = \frac{80-50}{16.583}\sqrt{0.5\times0.5}
$$

$$
r_{pb} = \frac{30}{16.583}\times\sqrt{0.25}
$$

$$
r_{pb} = 1.809\times0.5
$$

$$
r_{pb}=0.9045
$$

Therefore, the final answer is:

$$
\boxed{r_{pb}\approx+0.905}
$$

### Step 5: Verify the Result Using the Alternative Formula

First, calculate the sample standard deviation:

$$
s_y = \sqrt{\frac{\sum(Y-\bar{Y})^2}{n-1}}
$$

Substituting the values:

$$
s_y = \sqrt{\frac{2750}{10-1}}
$$

$$
s_y = \sqrt{\frac{2750}{9}}
$$

$$
\boxed{s_y=17.480}
$$

Now, apply the alternative point biserial correlation formula:

$$
r_{pb} = \frac{M_1-M_0}{s_y}\sqrt{\frac{n_1n_0}{n(n-1)}}
$$

Substituting the values:

$$
r_{pb} = \frac{80-50}{17.480}\sqrt{\frac{5\times5}{10\times9}}
$$

$$
r_{pb} = \frac{30}{17.480}\sqrt{\frac{25}{90}}
$$

$$
r_{pb} = 1.716\times0.527
$$

$$
\boxed{r_{pb}\approx+0.905}
$$

Both calculation methods produce approximately the same result, confirming the correctness of the answer.

---

## 6. Interpretation of Results

The point biserial correlation coefficient provides information about both the direction and strength of the relationship between the two variables.

### Meaning of the Sign

| Correlation Value    | Interpretation                          |
| -------------------- | --------------------------------------- |
| Positive \(r\_{pb}\) | Group 1 has a higher mean than Group 0. |
| Negative \(r\_{pb}\) | Group 1 has a lower mean than Group 0.  |
| \(r\_{pb}=0\)        | Both groups have identical mean values. |

**Note:** The direction of the correlation depends on how the two categories are coded. Reversing the binary codes changes the sign of the coefficient but does not affect its absolute magnitude.

### Strength of the Relationship

The strength of the relationship can be classified using the following general guidelines:

| Absolute Correlation Value (\( | r\_{pb}    | \)) | Strength |
| ------------------------------ | ---------- | --- | -------- |
| 0.00 – 0.09                    | Negligible |
| 0.10 – 0.29                    | Weak       |
| 0.30 – 0.49                    | Moderate   |
| 0.50 – 1.00                    | Strong     |

### Interpretation of the Numerical Example

The calculated point biserial correlation coefficient is:

$$
r_{pb}=+0.905
$$

This result indicates a strong positive association between studying and examination performance.

Students who studied achieved an average of 80 marks, whereas students who did not study obtained an average of 50 marks.

### Coefficient of Determination

The coefficient of determination is calculated by squaring the correlation coefficient:

$$
r_{pb}^2=(0.905)^2
$$

$$
r_{pb}^2\approx0.818
$$

Converting the result into a percentage:

$$
0.818\times100=81.8\%
$$

Therefore, approximately 81.8% of the variation in examination marks is associated with the study-group classification in this example.

---

## 7. Testing Statistical Significance

A t-test can be used to determine whether the calculated point biserial correlation is statistically significant.

The test statistic is calculated using the following formula:

$$
t = \frac{r_{pb}\sqrt{n-2}}{\sqrt{1-r_{pb}^2}}
$$

The degrees of freedom are determined by:

$$
df=n-2
$$

### Calculation Using the Numerical Example

Given:

- \(r\_{pb}=0.9045\)
- \(n=10\)
- \(r\_{pb}^2\approx0.818\)

Substituting the values into the formula:

$$
t = \frac{0.9045\sqrt{10-2}}{\sqrt{1-0.818}}
$$

$$
t = \frac{0.9045\sqrt{8}}{\sqrt{0.182}}
$$

$$
t = \frac{0.9045\times2.828}{0.427}
$$

$$
\boxed{t\approx5.99}
$$

Now, calculate the degrees of freedom:

$$
df=10-2
$$

$$
\boxed{df=8}
$$

At a 5% significance level for a two-tailed test, the critical t-value for 8 degrees of freedom is:

$$
t_{\text{critical}}=2.306
$$

Since:

$$
5.99>2.306
$$

The calculated t-value is greater than the critical value. Therefore, the correlation is statistically significant at the 5% level.

**Additional Note:** The significance test for point biserial correlation produces the same t-statistic as an independent-samples t-test comparing the means of the two groups. Consequently, both methods lead to the same statistical conclusion.

---

## 8. Comparison with Other Correlation Methods

Different correlation techniques are selected depending on the types of variables involved.

| Correlation Method                       | First Variable | Second Variable                                               |
| ---------------------------------------- | -------------- | ------------------------------------------------------------- |
| Pearson Correlation (\(r\))              | Continuous     | Continuous                                                    |
| Point Biserial Correlation (\(r\_{pb}\)) | Continuous     | Naturally dichotomous (e.g., Male/Female)                     |
| Biserial Correlation (\(r_b\))           | Continuous     | Artificially dichotomous (e.g., Pass/Fail created from marks) |
| Phi Coefficient (\(\phi\))               | Dichotomous    | Dichotomous                                                   |

---

## 9. Advantages and Limitations

### Advantages

1. It is relatively easy to calculate and interpret.
2. It indicates both the direction and strength of the relationship between two variables.
3. It can directly analyze a continuous variable against a categorical variable containing two groups.
4. Since it is a special case of Pearson's correlation, established statistical methods can be used for significance testing.

### Limitations

1. It is suitable only when the categorical variable contains exactly two categories.
2. Extreme observations in the continuous variable can influence the correlation result.
3. It generally assumes normality within groups and approximately equal variances.
4. It measures association but cannot independently establish a cause-and-effect relationship.
5. When the sizes of the two groups are highly unequal, the maximum possible correlation may be reduced.

---

## Conclusion

Point Biserial Correlation is a statistical technique used to measure the relationship between a continuous variable and a dichotomous variable. It evaluates the difference between the average values of two groups and expresses the relationship through a coefficient ranging from -1 to +1.

The coefficient can be interpreted as follows:

- **+1:** Represents a perfect positive relationship.
- **0:** Represents no linear relationship.
- **-1:** Represents a perfect negative relationship.

In the numerical example, the calculated point biserial correlation coefficient is approximately **+0.905**, demonstrating a strong positive association between studying and examination marks. The significance test also indicates that the observed relationship is statistically significant at the 5% level.

Thus, point biserial correlation is a useful statistical method for examining how membership in one of two categories is associated with a continuous numerical outcome.

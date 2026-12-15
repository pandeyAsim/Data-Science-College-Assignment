# Assignment 7: Analysis of Variance (ANOVA)

## Introduction

**Analysis of Variance (ANOVA)** is a statistical method used to determine whether the means of three or more groups are significantly different from one another.

It examines whether the observed differences among group averages are meaningful or simply caused by random variation. ANOVA does this by comparing the variation between groups with the variation within groups.

**Example:** Comparing the average examination marks of students belonging to three different colleges.

---

## 1. Why Use ANOVA Instead of Multiple t-Tests?

A **t-test** is designed to compare the means of only two groups. When there are three groups, we need three separate comparisons:

- Group A vs Group B
- Group A vs Group C
- Group B vs Group C

Performing multiple tests increases the probability of making a Type I error (incorrectly rejecting a true null hypothesis).

For three independent comparisons, the probability of getting at least one false positive is:

$$
P(\text{At least one false result}) = 1-(0.95)^3
$$

$$
=1-0.857375
$$

$$
=0.143 \approx 14.3\%
$$

Therefore, the overall error probability increases from 5% to approximately 14.3%.

ANOVA avoids this problem by comparing all groups through a single statistical test while maintaining the significance level at 5%.

---

## 2. Important Terms Used in ANOVA

| Term | Description |
|---|---|
| **Factor** | An independent variable used to divide observations into groups (e.g., College). |
| **Levels** | The different categories of a factor (e.g., College A, B, and C). |
| **Dependent Variable** | The continuous variable being measured (e.g., Examination Marks). |
| **Grand Mean** | The average of all observations from every group. |
| **Sum of Squares (SS)** | A measure of variation calculated by adding squared differences. |
| **Degrees of Freedom (df)** | The number of independent values that can vary in a calculation. |
| **Mean Square (MS)** | The average variation, calculated by dividing SS by its corresponding df. |
| **F-Ratio** | The ratio of between-group mean square to within-group mean square. |

The formula for Mean Square is:

$$
MS=\frac{SS}{df}
$$

---

## 3. Hypotheses in ANOVA

ANOVA uses two hypotheses to determine whether significant differences exist among group means.

**Null Hypothesis (\(H_0\)):**

All population group means are equal.

$$
H_0:\mu_1=\mu_2=\mu_3=\cdots=\mu_k
$$

**Alternative Hypothesis (\(H_1\)):**

At least one population mean is different from the others.

$$
H_1:\text{At least one group mean is different}
$$

**Decision Rule:**

- If the calculated F-value exceeds the critical F-value, reject the null hypothesis.
- If the calculated F-value is close to 1, there is generally insufficient evidence of significant differences among the group means.

---

## 4. Basic Concept of ANOVA

ANOVA divides the total variation present in a dataset into two major components:

1. Between-Group Variation
2. Within-Group Variation

The relationship can be expressed as:

$$
\text{Total Variation}=\text{Between-Group Variation}+\text{Within-Group Variation}
$$

The F-ratio is calculated as:

$$
F=\frac{\text{Between-Group Variation}}{\text{Within-Group Variation}}
$$

### Between-Group and Within-Group Variation

![ANOVA Variation](images/anova_variation.svg)

- **Between-Group Variation:** Measures how far the mean of each group is from the overall grand mean. It represents the variation associated with the independent factor.
- **Within-Group Variation:** Measures how far individual observations are from their respective group means. It represents random variation or experimental error.

The red arrows in the diagram represent the differences between individual group means and the grand mean. The thin lines represent the differences between individual observations and their corresponding group means.

When between-group variation is considerably greater than within-group variation, the resulting F-ratio becomes larger.

---

## 5. Assumptions of ANOVA

ANOVA relies on several statistical assumptions to produce reliable results.

1. **Independence:** Each observation should be independent of the other observations within and across groups.
2. **Normality:** The dependent variable should be approximately normally distributed within each group.
3. **Homogeneity of Variance:** The variances of all groups should be approximately equal.
4. **Continuous Dependent Variable:** The variable being measured should be represented on a continuous numerical scale.

---

## 6. Types of ANOVA

### 6.1 One-Way ANOVA

**One-Way ANOVA** is used to compare the means of three or more groups based on a single independent variable, also known as a factor.

- It examines the influence of only one factor.
- It determines whether at least one group mean differs significantly from the others.
- **Example:** Comparing the examination marks of students from three different colleges.

**Formulas:**

Total Sum of Squares:

$$
SS_T=\sum_{j=1}^{k}\sum_{i=1}^{n_j}(x_{ij}-\bar{x})^2
$$

Between-Group Sum of Squares:

$$
SS_B=\sum_{j=1}^{k}n_j(\bar{x}_j-\bar{x})^2
$$

Within-Group Sum of Squares:

$$
SS_W=\sum_{j=1}^{k}\sum_{i=1}^{n_j}(x_{ij}-\bar{x}_j)^2
$$

Total variation is divided into between-group and within-group variation:

$$
SS_T=SS_B+SS_W
$$

Mean Square Between Groups:

$$
MS_B=\frac{SS_B}{k-1}
$$

Mean Square Within Groups:

$$
MS_W=\frac{SS_W}{N-k}
$$

F-Ratio:

$$
F=\frac{MS_B}{MS_W}
$$

**Where:**

| Symbol | Description |
|---|---|
| \(SS_T\) | Total Sum of Squares |
| \(SS_B\) | Sum of Squares Between Groups |
| \(SS_W\) | Sum of Squares Within Groups |
| \(MS_B\) | Mean Square Between Groups |
| \(MS_W\) | Mean Square Within Groups |
| \(x_{ij}\) | The \(i\)-th observation belonging to group \(j\) |
| \(\bar{x}_j\) | Mean of group \(j\) |
| \(n_j\) | Number of observations in group \(j\) |
| \(k\) | Total number of groups |
| \(N\) | Total number of observations |

**One-Way ANOVA Table:**

| Source of Variation | Sum of Squares (SS) | df | Mean Square (MS) | F |
|---|---|---|---|---|
| Between Groups | \(SS_B\) | \(k-1\) | \(MS_B\) | \(\frac{MS_B}{MS_W}\) |
| Within Groups (Error) | \(SS_W\) | \(N-k\) | \(MS_W\) | — |
| Total | \(SS_T\) | \(N-1\) | — | — |

### 6.2 Two-Way ANOVA

**Two-Way ANOVA** examines how two independent variables (factors) influence a single dependent variable.

- It analyzes two factors simultaneously.
- It evaluates the individual effect of each factor, known as the main effect.
- It also examines the interaction effect, which determines whether the influence of one factor changes depending on the level of the other factor.

**Example:** Examining how teaching methods and gender influence students' examination performance.

**Partition of Variation:**

$$
SS_T=SS_A+SS_B+SS_{AB}+SS_E
$$

**F-Ratio Formulas:**

For Factor A:

$$
F_A=\frac{MS_A}{MS_E}
$$

For Factor B:

$$
F_B=\frac{MS_B}{MS_E}
$$

For the Interaction Between A and B:

$$
F_{AB}=\frac{MS_{AB}}{MS_E}
$$

**Where:**

| Symbol | Description |
|---|---|
| \(MS_A\) | Mean Square of Factor A |
| \(MS_B\) | Mean Square of Factor B |
| \(MS_{AB}\) | Mean Square of the interaction between Factors A and B |
| \(MS_E\) | Mean Square Error (within cells) |
| \(a\) | Number of levels of Factor A |
| \(b\) | Number of levels of Factor B |
| \(n\) | Number of observations in each cell |

**Two-Way ANOVA Table:**

| Source of Variation | df | MS | F |
|---|---|---|---|
| Factor A | \(a-1\) | \(MS_A\) | \(\frac{MS_A}{MS_E}\) |
| Factor B | \(b-1\) | \(MS_B\) | \(\frac{MS_B}{MS_E}\) |
| Interaction (A × B) | \((a-1)(b-1)\) | \(MS_{AB}\) | \(\frac{MS_{AB}}{MS_E}\) |
| Error | \(ab(n-1)\) | \(MS_E\) | — |
| Total | \(abn-1\) | — | — |

Thus, Two-Way ANOVA performs three separate F-tests:

1. One test for Factor A.
2. One test for Factor B.
3. One test for the interaction between Factors A and B.

### 6.3 Repeated Measures ANOVA

**Repeated Measures ANOVA** is applied when the same participants are observed multiple times under different conditions or at different time intervals.

- It compares the means of repeated measurements collected from the same individuals.
- It accounts for variations caused by individual differences between participants.
- Removing subject-related variation can improve the statistical power of the analysis.

**Example:** Comparing students' examination marks before, during, and after completing a training program.

**Partition of Variation:**

$$
SS_T=SS_{\text{Condition}}+SS_{\text{Subjects}}+SS_{\text{Error}}
$$

**F-Ratio Formula:**

$$
F=\frac{MS_{\text{Condition}}}{MS_{\text{Error}}}
$$

**Where:**

| Symbol | Description | Degrees of Freedom |
|---|---|---|
| \(MS_{\text{Condition}}\) | Mean Square Between Measurement Conditions | \(k-1\) |
| \(MS_{\text{Subjects}}\) | Mean Square Between Subjects | \(n-1\) |
| \(MS_{\text{Error}}\) | Mean Square Error | \((k-1)(n-1)\) |

Here:

- \(k\) = Number of measurement conditions.
- \(n\) = Number of participants.

**Additional Assumption – Sphericity:**

Repeated Measures ANOVA also requires the assumption of sphericity. It means that the variances of the differences between every possible pair of measurement conditions should be approximately equal.

---

## 7. Numerical Example (One-Way ANOVA)

**Question:** The examination marks of five students from each of three different colleges are provided below. Using a 5% significance level, determine whether the average marks of the three colleges are significantly different.

**Given Data:**

| Student | College A | College B | College C |
|---|---:|---:|---:|
| 1 | 60 | 70 | 80 |
| 2 | 65 | 75 | 85 |
| 3 | 70 | 80 | 90 |
| 4 | 55 | 65 | 75 |
| 5 | 50 | 60 | 70 |
| **Total** | **300** | **350** | **400** |

### Step 1: Formulate the Hypotheses

Null Hypothesis:

$$
H_0:\mu_A=\mu_B=\mu_C
$$

Alternative Hypothesis:

$$
H_1:\text{At least one college mean is different}
$$

### Step 2: Calculate Group Means and Grand Mean

Mean of College A:

$$
\bar{x}_A=\frac{300}{5}=60
$$

Mean of College B:

$$
\bar{x}_B=\frac{350}{5}=70
$$

Mean of College C:

$$
\bar{x}_C=\frac{400}{5}=80
$$

Grand Mean:

$$
\bar{x}=\frac{300+350+400}{15}
$$

$$
=\frac{1050}{15}=70
$$

Therefore:

$$
\bar{x}_A=60,\quad \bar{x}_B=70,\quad \bar{x}_C=80
$$

### Step 3: Calculate Between-Group Sum of Squares (SSB)

Formula:

$$
SS_B=\sum_{j=1}^{k}n_j(\bar{x}_j-\bar{x})^2
$$

Substituting the values:

$$
SS_B=5(60-70)^2+5(70-70)^2+5(80-70)^2
$$

$$
=5(100)+5(0)+5(100)
$$

$$
=500+0+500
$$

$$
\boxed{SS_B=1000}
$$

### Step 4: Calculate Within-Group Sum of Squares (SSW)

For each college, calculate the squared difference between individual marks and their respective group mean.

| College A \((x-60)^2\) | College B \((x-70)^2\) | College C \((x-80)^2\) |
|---:|---:|---:|
| \((0)^2=0\) | \((0)^2=0\) | \((0)^2=0\) |
| \((5)^2=25\) | \((5)^2=25\) | \((5)^2=25\) |
| \((10)^2=100\) | \((10)^2=100\) | \((10)^2=100\) |
| \((-5)^2=25\) | \((-5)^2=25\) | \((-5)^2=25\) |
| \((-10)^2=100\) | \((-10)^2=100\) | \((-10)^2=100\) |
| **250** | **250** | **250** |

Adding the squared deviations:

$$
SS_W=250+250+250
$$

$$
\boxed{SS_W=750}
$$

### Step 5: Calculate Total Sum of Squares (SST)

The total sum of squares is obtained by adding between-group and within-group variation.

$$
SS_T=SS_B+SS_W
$$

$$
=1000+750
$$

$$
\boxed{SS_T=1750}
$$

**Verification:**

Calculating the total squared deviations directly from all 15 observations using the grand mean of 70 also gives:

$$
SS_T=750+250+750=1750
$$

Therefore, the calculated total sum of squares is correct.

### Step 6: Calculate Degrees of Freedom

Given:

- Number of groups, \(k=3\)
- Total observations, \(N=15\)

Between-Group Degrees of Freedom:

$$
df_{\text{between}}=k-1
$$

$$
=3-1=\boxed{2}
$$

Within-Group Degrees of Freedom:

$$
df_{\text{within}}=N-k
$$

$$
=15-3=\boxed{12}
$$

Total Degrees of Freedom:

$$
df_{\text{total}}=N-1
$$

$$
=15-1=\boxed{14}
$$

### Step 7: Calculate Mean Squares and F-Ratio

**Mean Square Between Groups:**

$$
MS_B=\frac{SS_B}{k-1}
$$

$$
=\frac{1000}{2}
$$

$$
\boxed{MS_B=500}
$$

**Mean Square Within Groups:**

$$
MS_W=\frac{SS_W}{N-k}
$$

$$
=\frac{750}{12}
$$

$$
\boxed{MS_W=62.5}
$$

**Calculate F-Ratio:**

$$
F=\frac{MS_B}{MS_W}
$$

$$
=\frac{500}{62.5}
$$

$$
\boxed{F=8.0}
$$

### Step 8: Construct the ANOVA Table

| Source of Variation | SS | df | MS | F |
|---|---:|---:|---:|---:|
| Between Groups | 1000 | 2 | 500 | 8.0 |
| Within Groups | 750 | 12 | 62.5 | — |
| **Total** | **1750** | **14** | — | — |

### Step 9: Make the Statistical Decision

At a 5% significance level, the critical F-value for 2 and 12 degrees of freedom is:

$$
F_{0.05}(2,12)=3.89
$$

Calculated F-value:

$$
F=8.0
$$

Comparison:

$$
8.0>3.89
$$

Since the calculated F-value is greater than the critical value, we reject the null hypothesis.

The corresponding p-value is approximately:

$$
p\approx0.006
$$

**Final Result:** There is a statistically significant difference among the average examination marks of the three colleges at the 5% significance level.

### Step 10: Calculate Effect Size

The effect size can be measured using Eta Squared (\(\eta^2\)).

Formula:

$$
\eta^2=\frac{SS_B}{SS_T}
$$

Substituting the values:

$$
\eta^2=\frac{1000}{1750}
$$

$$
\boxed{\eta^2=0.571}
$$

Therefore, approximately **57.1% of the total variation** in examination marks is associated with the college attended by the students.

---

## 8. Post-Hoc Tests

ANOVA determines whether statistically significant differences exist among group means. However, it does not directly identify which specific groups are different.

**Post-hoc tests** are conducted after a significant ANOVA result to identify the groups responsible for the differences.

Common post-hoc methods include:

1. **Tukey's HSD (Honestly Significant Difference):** Compares every possible pair of group means.
2. **Bonferroni Test:** Adjusts the significance level according to the number of comparisons being performed.
3. **Scheffé Test:** A more conservative method that can be used for different types of group comparisons.

### Tukey's HSD for the Given Example

Formula:

$$
HSD=q_{\alpha}\sqrt{\frac{MS_W}{n}}
$$

Given:

- \(q_{\alpha}=3.77\)
- \(MS_W=62.5\)
- \(n=5\)

Substituting:

$$
HSD=3.77\sqrt{\frac{62.5}{5}}
$$

$$
=3.77\sqrt{12.5}
$$

$$
=3.77\times3.536
$$

$$
\boxed{HSD=13.33}
$$

Here, \(q_{\alpha}=3.77\) represents the critical value of the studentized range for three groups, 12 degrees of freedom, and a 5% significance level.

**Pairwise Comparison:**

| Comparison | Difference in Means | Comparison with 13.33 | Result |
|---|---:|---|---|
| College A vs College B | 10 | \(10<13.33\) | Not Significant |
| College B vs College C | 10 | \(10<13.33\) | Not Significant |
| College A vs College C | 20 | \(20>13.33\) | Significant |

**Conclusion of Post-Hoc Test:**

The comparison indicates that the significant difference exists between College A and College C. The differences between College A and B, and College B and C, are not statistically significant according to Tukey's HSD.

---

## 9. Comparison Between the Three Types of ANOVA

| Basis | One-Way ANOVA | Two-Way ANOVA | Repeated Measures ANOVA |
|---|---|---|---|
| Number of Factors | One | Two | Usually one (time or condition) |
| Participants | Different groups | Different groups | Same participants across conditions |
| Interaction Effect | Not examined | Examined | Not examined in the one-factor design |
| Number of F-Tests | One | Three (A, B, and A × B) | One for conditions |
| Error Term | Within-group variation | Within-cell variation | Error after accounting for subject differences |
| Purpose | Compare group means | Analyze two factors and their interaction | Compare repeated measurements |
| Example | Marks from three colleges | Marks based on gender and teaching method | Marks before, during, and after training |

---

## 10. Advantages and Limitations of ANOVA

### Advantages

1. It allows the comparison of multiple groups using a single statistical test while controlling the Type I error at the selected significance level.
2. It can examine the effects of multiple independent variables and their interactions through Two-Way ANOVA.
3. It separates total variation into meaningful components, making the analysis easier to understand.
4. It is widely applied in research areas such as education, agriculture, medicine, business, and experimental studies.

### Limitations

1. ANOVA only indicates whether a significant difference exists among groups. Additional post-hoc tests are required to identify the specific groups that differ.
2. Results may become unreliable when important assumptions, such as normality and equal variance, are seriously violated.
3. The analysis can be affected by extreme values or outliers.
4. It requires a continuous dependent variable.

---

## Conclusion

Analysis of Variance (ANOVA) is an important statistical technique for comparing the means of three or more groups. It determines whether meaningful differences exist by examining between-group and within-group variation through the F-ratio.

The three main types of ANOVA are:

- **One-Way ANOVA:** Compares group means using a single independent factor.
- **Two-Way ANOVA:** Examines two independent factors and their interaction effect.
- **Repeated Measures ANOVA:** Compares measurements collected from the same participants under different conditions or at different times.

In the numerical example, the calculated F-value was 8.0, which exceeded the critical value of 3.89. Therefore, the null hypothesis was rejected, indicating a significant difference among the average marks of the three colleges.

Furthermore, Tukey's HSD identified College A and College C as the pair with a statistically significant difference.
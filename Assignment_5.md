# Assignment 5: Comparison Between Probability Density Function (PDF) and Cumulative Distribution Function (CDF)

## Introduction

- **Probability Density Function (PDF)** describes how probability is distributed across different values of a continuous random variable.
- **Cumulative Distribution Function (CDF)** represents the accumulated probability that a random variable is less than or equal to a specified value.

---

## 1. Probability Density Function (PDF)

A **Probability Density Function (PDF)** is a mathematical function used to represent the probability distribution of a continuous random variable. It indicates how probability is distributed across a particular range of values.

**Formula:**

$$
P(a \leq X \leq b)=\int_a^b f(x)\,dx
$$

**Where:**

| **Symbol** | **Description**                                       |
| :--------- | :---------------------------------------------------- |
| `f(x)`     | Represents the probability density function.          |
| `a, b`     | Represent the lower and upper limits of the interval. |

**Properties:**

1. The value of a PDF cannot be negative: `f(x) ≥ 0`.
2. The total area under the PDF curve is always equal to 1.
3. The probability of a continuous random variable having an exact single value is zero: `P(X = a) = 0`.

**Graph:**

![Probability Density Function Graph](images/pdf_graph.svg)

_The shaded region between `a` and `b` represents the probability that the random variable falls within that interval._

---

## 2. Cumulative Distribution Function (CDF)

A **Cumulative Distribution Function (CDF)** is a mathematical function that determines the probability of a random variable taking a value less than or equal to a specified value. It represents the accumulated probability up to that point.

**Formula:**

$$
F(x)=P(X\leq x)
$$

For a continuous random variable, it can also be expressed as:

$$
F(x)=\int_{-\infty}^{x} f(t)\,dt
$$

**Where:**

| **Symbol** | **Description**                                  |
| :--------- | :----------------------------------------------- |
| `F(x)`     | Represents the cumulative distribution function. |
| `f(t)`     | Represents the probability density function.     |

**Properties:**

1. The value of a CDF always remains between 0 and 1.
2. It is a non-decreasing function, meaning its value never decreases as `x` increases.
3. Its limiting values are `F(-∞) = 0` and `F(+∞) = 1`.
4. It represents the total probability accumulated up to a particular value.

**Graph:**

![Cumulative Distribution Function Graph](images/cdf_graph.svg)

_The CDF curve gradually increases from 0 towards 1, showing the accumulation of probability. It never decreases._

---

## Comparison Table

| **#** | **Basis**       | **Probability Density Function (PDF)**                                          | **Cumulative Distribution Function (CDF)**                                                     |
| :---: | :-------------- | :------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------- |
|   1   | **Meaning**     | Describes the density of probability across different values.                   | Represents the accumulated probability up to a specified value.                                |
|   2   | **Formula**     | `P(a ≤ X ≤ b) = ∫ₐᵇ f(x) dx`                                                    | `F(x) = P(X ≤ x)`                                                                              |
|   3   | **Range**       | Always non-negative and may have values greater than 1.                         | Always lies between 0 and 1.                                                                   |
|   4   | **Shape**       | Can have different shapes, such as a bell-shaped curve.                         | Always non-decreasing and generally has an S-shaped curve for common continuous distributions. |
|   5   | **Probability** | Probability is calculated by finding the area under the curve over an interval. | Probability can be obtained directly from the function's value.                                |

---

## Conclusion

PDF and CDF are two important concepts in probability and statistics. The Probability Density Function describes how probability is distributed over a range of values, whereas the Cumulative Distribution Function calculates the total probability accumulated up to a particular value. In simple terms, the CDF represents the accumulated area under the PDF curve.

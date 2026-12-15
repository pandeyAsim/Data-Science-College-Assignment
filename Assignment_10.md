# Assignment 10: Numerical on Multivariate Linear Regression

## 1. Introduction

**Multivariate Linear Regression** is a statistical and supervised machine learning technique used to predict a dependent variable using two or more independent variables (predictors).

Unlike simple linear regression, which considers only one predictor, multivariate linear regression examines how multiple factors influence a particular outcome.

The general mathematical representation is:

$$
Y = \beta_0 + \beta_1X_1 + \beta_2X_2 + \cdots + \beta_pX_p + \epsilon
$$

Where:

- \(Y\) = Dependent or response variable
- \(X_1, X_2, \ldots, X_p\) = Independent variables or predictors
- \(\beta_0\) = Intercept
- \(\beta_1, \beta_2, \ldots, \beta_p\) = Regression coefficients
- \(\epsilon\) = Random error term

### Normal Equation Method

The coefficients of a multivariate linear regression model can be calculated using the matrix-based Normal Equation:

$$
\boxed{\hat{\beta} = (X^TX)^{-1}X^TY}
$$

Where:

- \(X\) = Design matrix containing the predictors and intercept column
- \(X^T\) = Transpose of the design matrix
- \(Y\) = Vector of observed dependent-variable values
- \(\hat{\beta}\) = Estimated regression coefficients
- \((X^TX)^{-1}\) = Inverse of the matrix \(X^TX\)

## 2. Numerical Problem: Predicting Final Examination Scores

### Problem Statement

The following dataset contains information about five students, including their study hours, the number of practice examinations they completed, and their final examination scores.

Using this information, develop a two-predictor multivariate linear regression model:

$$
Y = \beta_0 + \beta_1X_1 + \beta_2X_2
$$

Calculate the regression coefficients using the matrix (Normal Equation) method. Also, determine the coefficient of determination (\(R^2\)) and adjusted \(R^2\), and explain the results.

### Given Dataset

| Student | Study Hours (\(X_1\)) | Practice Exams (\(X_2\)) | Exam Score (\(Y\)) |
| ------: | --------------------: | -----------------------: | -----------------: |
|       1 |                     2 |                        1 |                 60 |
|       2 |                     3 |                        2 |                 75 |
|       3 |                     4 |                        2 |                 85 |
|       4 |                     5 |                        3 |                 95 |
|       5 |                     6 |                        4 |                100 |

Here:

- \(X_1\) represents the number of hours spent studying.
- \(X_2\) represents the number of practice examinations taken.
- \(Y\) represents the final examination score.

## 3. Solution Using the Matrix Method

### Step 1: Construct the Design Matrix

There are five observations (\(n=5\)) and two independent variables (\(p=2\)).

To calculate the intercept \(\beta_0\), an additional column containing only 1s is included in the design matrix.

Therefore, the design matrix \(X\) is:

$$
X =
\begin{bmatrix}
1 & 2 & 1 \\
1 & 3 & 2 \\
1 & 4 & 2 \\
1 & 5 & 3 \\
1 & 6 & 4
\end{bmatrix}
$$

The dependent-variable vector is:

$$
Y =
\begin{bmatrix}
60 \\
75 \\
85 \\
95 \\
100
\end{bmatrix}
$$

The coefficient vector is:

$$
\beta =
\begin{bmatrix}
\beta_0 \\
\beta_1 \\
\beta_2
\end{bmatrix}
$$

### Step 2: Calculate the Required Summations

Before calculating \(X^TX\) and \(X^TY\), we need the following values:

- \(X_1\)
- \(X_2\)
- \(Y\)
- \(X_1^2\)
- \(X_2^2\)
- \(X_1X_2\)
- \(X_1Y\)
- \(X_2Y\)

The calculations are presented below:

| \(X_1\) | \(X_2\) |   \(Y\) | \(X_1^2\) | \(X_2^2\) | \(X_1X_2\) | \(X_1Y\) | \(X_2Y\) |
| ------: | ------: | ------: | --------: | --------: | ---------: | -------: | -------: |
|       2 |       1 |      60 |         4 |         1 |          2 |      120 |       60 |
|       3 |       2 |      75 |         9 |         4 |          6 |      225 |      150 |
|       4 |       2 |      85 |        16 |         4 |          8 |      340 |      170 |
|       5 |       3 |      95 |        25 |         9 |         15 |      475 |      285 |
|       6 |       4 |     100 |        36 |        16 |         24 |      600 |      400 |
|  **20** |  **12** | **415** |    **90** |    **34** |     **55** | **1760** | **1065** |

Thus, the required summations are:

$$
\sum X_1 = 20
$$

$$
\sum X_2 = 12
$$

$$
\sum Y = 415
$$

$$
\sum X_1^2 = 90
$$

$$
\sum X_2^2 = 34
$$

$$
\sum X_1X_2 = 55
$$

$$
\sum X_1Y = 1760
$$

$$
\sum X_2Y = 1065
$$

### Step 3: Calculate \(X^TX\) and \(X^TY\)

Using the matrix multiplication method:

$$
X^TX =
\begin{bmatrix}
n & \sum X_1 & \sum X_2 \\
\sum X_1 & \sum X_1^2 & \sum X_1X_2 \\
\sum X_2 & \sum X_1X_2 & \sum X_2^2
\end{bmatrix}
$$

Substituting the calculated values:

$$
X^TX =
\begin{bmatrix}
5 & 20 & 12 \\
20 & 90 & 55 \\
12 & 55 & 34
\end{bmatrix}
$$

Similarly:

$$
X^TY =
\begin{bmatrix}
\sum Y \\
\sum X_1Y \\
\sum X_2Y
\end{bmatrix}
$$

Therefore:

$$
X^TY =
\begin{bmatrix}
415 \\
1760 \\
1065
\end{bmatrix}
$$

### Step 4: Find the Inverse of \(X^TX\)

According to the Normal Equation:

$$
\hat{\beta} = (X^TX)^{-1}X^TY
$$

First, calculate the determinant of \(X^TX\).

$$
|X^TX| =
\begin{vmatrix}
5 & 20 & 12 \\
20 & 90 & 55 \\
12 & 55 & 34
\end{vmatrix}
$$

Expanding along the first row:

$$
= 5(90 \times 34 - 55 \times 55)
$$

$$
-20(20 \times 34 - 55 \times 12)
$$

$$
+12(20 \times 55 - 90 \times 12)
$$

Simplifying:

$$
=5(35)-20(20)+12(20)
$$

$$
=175-400+240
$$

Therefore:

$$
\boxed{|X^TX|=15}
$$

Since the determinant is non-zero, the inverse of \(X^TX\) exists.

The adjugate matrix is:

$$
\operatorname{adj}(X^TX)=
\begin{bmatrix}
35 & -20 & 20 \\
-20 & 26 & -35 \\
20 & -35 & 50
\end{bmatrix}
$$

Using the inverse matrix formula:

$$
A^{-1}=\frac{1}{|A|}\operatorname{adj}(A)
$$

We get:

$$
(X^TX)^{-1}=
\frac{1}{15}
\begin{bmatrix}
35 & -20 & 20 \\
-20 & 26 & -35 \\
20 & -35 & 50
\end{bmatrix}
$$

In decimal form:

$$
(X^TX)^{-1}=
\begin{bmatrix}
2.3333 & -1.3333 & 1.3333 \\
-1.3333 & 1.7333 & -2.3333 \\
1.3333 & -2.3333 & 3.3333
\end{bmatrix}
$$

### Step 5: Calculate the Regression Coefficients

Now, substitute the calculated matrices into the Normal Equation:

$$
\hat{\beta}=(X^TX)^{-1}X^TY
$$

$$
=
\frac{1}{15}
\begin{bmatrix}
35 & -20 & 20 \\
-20 & 26 & -35 \\
20 & -35 & 50
\end{bmatrix}
\begin{bmatrix}
415 \\
1760 \\
1065
\end{bmatrix}
$$

After matrix multiplication:

$$
=
\frac{1}{15}
\begin{bmatrix}
625 \\
185 \\
-50
\end{bmatrix}
$$

Therefore:

$$
\beta_0=\frac{625}{15}=41.667
$$

$$
\beta_1=\frac{185}{15}=12.333
$$

$$
\beta_2=\frac{-50}{15}=-3.333
$$

The estimated regression coefficients are:

| Coefficient | Calculated Value |
| ----------- | ---------------: |
| \(\beta_0\) |           41.667 |
| \(\beta_1\) |           12.333 |
| \(\beta_2\) |           -3.333 |

Hence, the fitted multivariate linear regression equation is:

$$
\boxed{\hat{Y}=41.667+12.333X_1-3.333X_2}
$$

### Step 6: Calculate Predicted Values and Residuals

The average examination score is:

$$
\bar{Y}=\frac{\sum Y}{n}
$$

$$
=\frac{415}{5}
$$

$$
\boxed{\bar{Y}=83}
$$

Using the regression equation:

$$
\hat{Y}=41.667+12.333X_1-3.333X_2
$$

We calculate the predicted values for all five students.

The residual is the difference between the actual and predicted values:

$$
e=Y-\hat{Y}
$$

The squared residual is:

$$
e^2=(Y-\hat{Y})^2
$$

The complete calculations are shown below:

|   Student | Actual \(Y\) | Predicted \(\hat{Y}\) | Residual \(e\) |    \(e^2\) | \((Y-\bar{Y})^2\) |
| --------: | -----------: | --------------------: | -------------: | ---------: | ----------------: |
|         1 |           60 |                63.000 |         -3.000 |      9.000 |               529 |
|         2 |           75 |                72.000 |          3.000 |      9.000 |                64 |
|         3 |           85 |                84.333 |          0.667 |      0.444 |                 4 |
|         4 |           95 |                93.333 |          1.667 |      2.778 |               144 |
|         5 |          100 |               102.333 |         -2.333 |      5.444 |               289 |
| **Total** |      **415** |               **415** |          **0** | **26.667** |          **1030** |

### Step 7: Calculate the Sum of Squares

To evaluate the performance of the regression model, three statistical quantities are required.

**1. Total Sum of Squares (SST)**

SST represents the total variation of the actual observations around their mean.

$$
SST=\sum(Y-\bar{Y})^2
$$

From the previous calculation:

$$
\boxed{SST=1030}
$$

**2. Sum of Squared Errors (SSE)**

SSE represents the total squared difference between actual and predicted values.

$$
SSE=\sum(Y-\hat{Y})^2
$$

Therefore:

$$
SSE=9+9+0.444+2.778+5.444
$$

$$
\boxed{SSE=26.667}
$$

**3. Regression Sum of Squares (SSR)**

SSR represents the variation explained by the regression model.

$$
SSR=SST-SSE
$$

Substituting the values:

$$
SSR=1030-26.667
$$

$$
\boxed{SSR=1003.333}
$$

### Step 8: Calculate \(R^2\) and Adjusted \(R^2\)

**1. Coefficient of Determination (\(R^2\))**

The coefficient of determination measures how much of the variation in the dependent variable is explained by the regression model.

Its formula is:

$$
R^2=1-\frac{SSE}{SST}
$$

Substituting the calculated values:

$$
R^2=1-\frac{26.667}{1030}
$$

$$
R^2=1-0.0259
$$

$$
\boxed{R^2=0.9741}
$$

Converting into percentage:

$$
R^2=0.9741\times100
$$

$$
\boxed{R^2=97.41\%}
$$

**2. Adjusted Coefficient of Determination**

Adjusted \(R^2\) considers both the number of predictors and the number of observations in the regression model. It provides a modified measure of model fit by accounting for the number of independent variables.

The formula is:

$$
R^2_{\text{adj}}=
1-(1-R^2)\left(\frac{n-1}{n-p-1}\right)
$$

Where:

- \(n\) = Number of observations
- \(p\) = Number of independent variables
- \(R^2\) = Coefficient of determination

Given:

$$
n=5,\quad p=2,\quad R^2=0.9741
$$

Substituting these values:

$$
R^2_{\text{adj}}=
1-(1-0.9741)\left(\frac{5-1}{5-2-1}\right)
$$

$$
=1-(0.0259)\left(\frac{4}{2}\right)
$$

$$
=1-(0.0259\times2)
$$

$$
\boxed{R^2_{\text{adj}}=0.9482}
$$

In percentage form:

$$
\boxed{R^2_{\text{adj}}=94.82\%}
$$

## 4. Interpretation of the Results

The estimated regression model is:

$$
\hat{Y}=41.667+12.333X_1-3.333X_2
$$

The individual coefficients can be interpreted as follows:

**1. Intercept (\(\beta_0=41.667\))**

The intercept indicates that the predicted examination score is approximately 41.667 when both study hours and practice examinations are zero. However, this baseline value may not have practical significance in the given dataset.

**2. Study Hours Coefficient (\(\beta_1=12.333\))**

Keeping the number of practice examinations unchanged, an additional hour of studying increases the predicted examination score by approximately 12.33 marks.

**3. Practice Exams Coefficient (\(\beta_2=-3.333\))**

When study hours remain constant, one additional practice examination is associated with a decrease of approximately 3.33 marks in the predicted score.

This negative coefficient should not be interpreted as evidence that practice examinations are harmful. It may result from multicollinearity, which occurs when independent variables are strongly correlated with one another.

In this dataset, students who study more also tend to take more practice examinations, making it difficult to separate the individual effects of these predictors reliably.

### Example Prediction

Consider a student who studies for 5 hours and completes 3 practice examinations.

Using the regression equation:

$$
\hat{Y}=41.667+12.333(5)-3.333(3)
$$

$$
=41.667+61.665-9.999
$$

$$
\boxed{\hat{Y}\approx93.33}
$$

Therefore, the predicted final examination score is approximately **93.33 marks**.

## 5. Final Result

The calculated results of the multivariate linear regression model are summarized below:

| Measurement                              |                                Result |
| ---------------------------------------- | ------------------------------------: |
| Intercept (\(\beta_0\))                  |                                41.667 |
| Study Hours Coefficient (\(\beta_1\))    |                                12.333 |
| Practice Exams Coefficient (\(\beta_2\)) |                                -3.333 |
| Regression Equation                      | \(\hat{Y}=41.667+12.333X_1-3.333X_2\) |
| SST                                      |                                  1030 |
| SSE                                      |                                26.667 |
| SSR                                      |                              1003.333 |
| \(R^2\)                                  |                                0.9741 |
| Adjusted \(R^2\)                         |                                0.9482 |

**Conclusion of the numerical analysis:**

The regression model explains approximately 97.41% of the variation in examination scores. After accounting for the number of predictors, the adjusted \(R^2\) is approximately 94.82%.

These values indicate a strong fit to the given observations. However, because the dataset contains only five students and the predictors are correlated, the results should be interpreted cautiously.

## 6. Important Formulas

The following formulas are used throughout multivariate linear regression:

**Regression Model:**

$$
Y=X\beta+\epsilon
$$

**Normal Equation:**

$$
\hat{\beta}=(X^TX)^{-1}X^TY
$$

**Predicted Values:**

$$
\hat{Y}=X\hat{\beta}
$$

**Total Sum of Squares:**

$$
SST=\sum(Y-\bar{Y})^2
$$

**Sum of Squared Errors:**

$$
SSE=\sum(Y-\hat{Y})^2
$$

**Regression Sum of Squares:**

$$
SSR=SST-SSE
$$

**Coefficient of Determination:**

$$
R^2=1-\frac{SSE}{SST}
$$

**Adjusted Coefficient of Determination:**

$$
R^2_{\text{adj}}=
1-(1-R^2)\left(\frac{n-1}{n-p-1}\right)
$$

## 7. Conclusion

Multivariate Linear Regression is an important statistical and machine learning method for predicting an outcome using multiple independent variables.

In this numerical problem, the Normal Equation method was applied to estimate the regression coefficients using the matrix operations \(X^TX\), \(X^TY\), and the inverse of \(X^TX\).

The resulting model uses study hours and the number of practice examinations to estimate students' final examination scores. The calculated \(R^2\) of 0.9741 and adjusted \(R^2\) of 0.9482 indicate that the model explains a large proportion of the variation in the given examination scores.

This method is useful in data analysis, prediction, forecasting, and understanding relationships among multiple variables.

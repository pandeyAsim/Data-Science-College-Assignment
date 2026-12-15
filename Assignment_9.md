# Assignment 9: Linear Regression

## 1. Introduction to Linear Regression

**Linear Regression** is a supervised machine learning and statistical technique used to establish the relationship between a dependent variable and one or more independent variables.

It is mainly used to predict continuous numerical values by identifying the best-fitting straight line through the given data points.

For example, linear regression can be used to estimate a student's marks based on the number of hours spent studying.

- **Dependent Variable (Y):** The value that we want to predict.
- **Independent Variable (X):** The variable used to predict the dependent variable.

## 2. Types of Linear Regression

### 2.1 Simple Linear Regression

Simple Linear Regression examines the relationship between one independent variable and one dependent variable.

**Mathematical Equation:**

$$
\hat{y} = b_0 + b_1x
$$

### 2.2 Multiple Linear Regression

Multiple Linear Regression examines the relationship between two or more independent variables and a single dependent variable.

**Mathematical Equation:**

$$
\hat{y} = b_0 + b_1x_1 + b_2x_2 + \cdots + b_kx_k
$$

Where:

| Symbol                       | Description                               |
| ---------------------------- | ----------------------------------------- |
| \(\hat{y}\)                  | Predicted value of the dependent variable |
| \(b_0\)                      | Intercept of the regression line          |
| \(b_1, b_2, \ldots, b_k\)    | Regression coefficients                   |
| \(x, x_1, x_2, \ldots, x_k\) | Independent variables                     |

## 3. Working Principle of Linear Regression

Linear Regression works by finding the best-fitting straight line that represents the relationship between the independent and dependent variables.

It uses the **Least Squares Method** to minimize the sum of squared differences between the actual values and the predicted values.

The objective function is:

$$
SSE = \sum_{i=1}^{n}(y_i-\hat{y}_i)^2
$$

Where:

- \(SSE\) = Sum of Squared Errors
- \(y_i\) = Actual value
- \(\hat{y}\_i\) = Predicted value
- \(n\) = Total number of observations

The slope and intercept of the regression line are calculated using:

**Slope:**

$$
b_1 = \frac{\sum (x_i-\bar{x})(y_i-\bar{y})}{\sum (x_i-\bar{x})^2}
$$

**Intercept:**

$$
b_0 = \bar{y}-b_1\bar{x}
$$

The resulting regression line passes through the point \((\bar{x},\bar{y})\).

## 4. Goodness of Fit (R-Squared)

**R-Squared (\(R^2\))** is a statistical measure used to determine how well a regression model explains the variation in the dependent variable.

It indicates the proportion of variation in the dependent variable that can be explained by the independent variable or variables.

**Formula:**

$$
R^2 = 1-\frac{SSE}{SST}
$$

Where:

- \(SSE\) = Sum of Squared Errors
- \(SST\) = Total Sum of Squares

The Total Sum of Squares is calculated as:

$$
SST = \sum_{i=1}^{n}(y_i-\bar{y})^2
$$

**Interpretation of R-Squared:**

- \(R^2 = 0\): The model explains none of the variation in the dependent variable.
- \(R^2 = 1\): The model explains all the variation in the dependent variable.
- \(R^2 = 0.6\): The model explains 60% of the variation in the dependent variable.

For simple linear regression, the coefficient of determination is equal to the square of the correlation coefficient:

$$
R^2 = r^2
$$

## 5. Numerical Example of Linear Regression

Consider the following dataset showing the relationship between study hours and marks obtained by students.

| Study Hours (X) | Marks (Y) |
| --------------: | --------: |
|               1 |         2 |
|               2 |         4 |
|               3 |         5 |
|               4 |         4 |
|               5 |         5 |

### Step 1: Calculate the Mean

Mean of X:

$$
\bar{x} = \frac{1+2+3+4+5}{5} = 3
$$

Mean of Y:

$$
\bar{y} = \frac{2+4+5+4+5}{5} = 4
$$

### Step 2: Calculate the Slope (\(b_1\))

Using the formula:

$$
b_1 = \frac{\sum (x_i-\bar{x})(y_i-\bar{y})}{\sum (x_i-\bar{x})^2}
$$

The required calculations are:

$$
\sum (x_i-\bar{x})(y_i-\bar{y}) = 6
$$

$$
\sum (x_i-\bar{x})^2 = 10
$$

Therefore,

$$
b_1 = \frac{6}{10} = 0.6
$$

### Step 3: Calculate the Intercept (\(b_0\))

Using the formula:

$$
b_0 = \bar{y}-b_1\bar{x}
$$

Substituting the values:

$$
b_0 = 4-(0.6 \times 3)
$$

$$
b_0 = 4-1.8 = 2.2
$$

### Step 4: Construct the Regression Equation

The general equation is:

$$
\hat{y}=b_0+b_1x
$$

Substituting the calculated values:

$$
\boxed{\hat{y}=2.2+0.6x}
$$

This is the regression equation for the given dataset.

### Step 5: Predict the Marks

Suppose a student studies for 6 hours. The predicted marks can be calculated as follows:

$$
\hat{y}=2.2+(0.6 \times 6)
$$

$$
\boxed{\hat{y}=5.8}
$$

Therefore, the predicted marks for a student who studies for 6 hours are **5.8**.

### Step 6: Calculate R-Squared (\(R^2\))

We know that:

$$
R^2=1-\frac{SSE}{SST}
$$

For the given dataset:

$$
SSE = 2.4
$$

$$
SST = 6
$$

Substituting the values:

$$
R^2=1-\frac{2.4}{6}
$$

$$
R^2=1-0.4
$$

$$
\boxed{R^2=0.6}
$$

**Interpretation:** The value of \(R^2=0.6\) indicates that approximately 60% of the variation in marks can be explained by the number of study hours.

### Step 7: Calculate the Correlation Coefficient

For simple linear regression:

$$
R^2=r^2
$$

Therefore,

$$
r=\sqrt{0.6}
$$

$$
\boxed{r\approx 0.775}
$$

This indicates a positive relationship between study hours and marks.

## 6. Linear Regression Diagram

The following diagram illustrates the concept of Linear Regression:

![Linear Regression](images/linear_regression.svg)

## 7. Assumptions of Linear Regression

Linear Regression is based on several important assumptions:

1. **Linearity:** There should be a linear relationship between the independent and dependent variables.
2. **Independence:** Observations should be independent of one another.
3. **Homoscedasticity:** The variance of errors should remain constant across different predicted values.
4. **Normality:** The residuals should approximately follow a normal distribution.
5. **No Multicollinearity:** In multiple linear regression, independent variables should not have strong correlations with one another.

## 8. Conclusion

Linear Regression is an important supervised machine learning technique used for predicting continuous numerical values. It establishes relationships between dependent and independent variables by fitting a best-fitting straight line to the given dataset.

The Least Squares Method helps determine the optimal regression line by minimizing prediction errors, while the R-Squared value measures how well the model explains variations in the dependent variable.

Linear Regression is widely applied in prediction, forecasting, trend analysis, and many real-world data science problems.

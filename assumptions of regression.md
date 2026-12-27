# Assumptions of Linear Regression

## 1. Linearity
The expected value of Y should have a linear relationship with the predictors, holding other predictors constant.

```mermaid
xychart-beta
    title "Linear relationship"
    x-axis "X" [1, 2, 3, 4, 5, 6]
    y-axis "Expected Y" 0 --> 14
    line [2, 4, 6, 8, 10, 12]
```

## 2. Homoscedasticity
The variance of errors should remain constant across predictor values.

```mermaid
xychart-beta
    title "Constant error variance"
    x-axis "Fitted value group" [1, 2, 3, 4, 5, 6]
    y-axis "Error variance" 0 --> 5
    bar [3, 3, 3, 3, 3, 3]
```

## 3. Independence
Errors should be independent of each other.

```mermaid
xychart-beta
    title "Illustrative errors with no obvious pattern"
    x-axis "Observation order" [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    y-axis "Residual" -4 --> 4
    bar [2, -1, -3, 1, 3, 1, -2, -1, 2, -2]
```

## 4. Normality
Errors should follow a normal distribution, mainly for classical statistical inference.

```mermaid
xychart-beta
    title "Bell-shaped error distribution"
    x-axis "Error interval" ["-3", "-2", "-1", "0", "1", "2", "3"]
    y-axis "Frequency" 0 --> 40
    bar [1, 5, 24, 40, 24, 5, 1]
```

## 5. No Multicollinearity
Independent variables should not be perfectly correlated; strong linear dependence can make coefficient estimates unstable.

```mermaid
xychart-beta
    title "Example of weak predictor correlation"
    x-axis "Predictor pair" ["X1-X2", "X1-X3", "X2-X3"]
    y-axis "Absolute correlation" 0 --> 1
    bar [0.1, 0.2, 0.1]
```

## 6. Exogeneity
The expected error should be zero for given independent variables.

```mermaid
xychart-beta
    title "Zero conditional mean of errors"
    x-axis "X group" [1, 2, 3, 4, 5, 6]
    y-axis "Expected error" -2 --> 2
    line [0, 0, 0, 0, 0, 0]
```

> These graphs use illustrative values, not real data. They explain the assumptions but do not prove that a fitted model satisfies them. Mermaid-compatible rendering is required.

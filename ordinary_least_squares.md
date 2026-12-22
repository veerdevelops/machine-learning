# Ordinary Least Squares (OLS)

## 1. Introduction

Ordinary Least Squares (OLS) is a statistical method used to find the best-fit line in linear regression by minimizing the sum of squared differences between actual and predicted values.

In simple linear regression, we use one independent variable to predict a dependent variable.

## 2. Equation of Simple Linear Regression

$$
\hat{y} = b_0 + b_1x
$$

- $x$: Independent variable
- $y$: Actual value
- $\hat{y}$: Predicted value
- $b_0$: Intercept (predicted value when $x=0$)
- $b_1$: Slope (change in predicted $y$ for a one-unit increase in $x$)

## 3. How OLS Works

1. Consider a possible regression line.
2. Calculate the predicted value for each data point.
3. Calculate the residual (actual value minus predicted value).
4. Square each residual.
5. Add all squared residuals.
6. Find the slope and intercept that minimize this sum.

### Residual

$$
e_i = y_i - \hat{y}_i
$$

### Sum of Squared Errors (SSE)

$$
SSE = \sum_{i=1}^{n}(y_i-\hat{y}_i)^2
$$

The objective of OLS is:

$$
\min_{b_0,b_1}\sum_{i=1}^{n}(y_i-b_0-b_1x_i)^2
$$

### Why square the errors?

- Prevents positive and negative errors from cancelling each other.
- Penalizes larger errors more heavily.
- Makes the objective differentiable and easy to optimize.

## 4. OLS Formulas

### Slope

$$
b_1 = \frac{\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})}{\sum_{i=1}^{n}(x_i-\bar{x})^2}
$$

### Intercept

$$
b_0 = \bar{y}-b_1\bar{x}
$$

Here, $\bar{x}$ and $\bar{y}$ are the means of the independent and dependent variables. The slope formula requires variation in $x$.

## 5. Solved Example

| X | Y |
|---|---|
| 1 | 2 |
| 2 | 3 |
| 3 | 5 |

### Step 1: Calculate the means

$$
\bar{x}=2,\qquad \bar{y}=\frac{10}{3}
$$

### Step 2: Calculate the slope

| X | Y | X - Mean X | Y - Mean Y | Product | Squared X deviation |
|---|---|---|---|---|---|
| 1 | 2 | -1 | -4/3 | 4/3 | 1 |
| 2 | 3 | 0 | -1/3 | 0 | 0 |
| 3 | 5 | 1 | 5/3 | 5/3 | 1 |
| | | | Total | 3 | 2 |

$$
b_1=\frac{3}{2}=1.5
$$

### Step 3: Calculate the intercept

$$
b_0=\frac{10}{3}-(1.5)(2)=\frac{1}{3}
$$

### Step 4: Write the regression equation

$$
\hat{y}=\frac{1}{3}+1.5x
$$

### Step 5: Calculate predictions and residuals

| X | Actual Y | Predicted Y | Residual | Squared residual |
|---|---|---|---|---|
| 1 | 2 | 11/6 | 1/6 | 1/36 |
| 2 | 3 | 10/3 | -1/3 | 1/9 |
| 3 | 5 | 29/6 | 1/6 | 1/36 |

$$
SSE=\frac{1}{36}+\frac{1}{9}+\frac{1}{36}=\frac{1}{6}
$$

For a new input $x=4$, the predicted value is approximately 6.33.

## 6. Python Implementation

Install dependencies using `pip install numpy scikit-learn matplotlib`.

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression

X = np.array([1, 2, 3]).reshape(-1, 1)
y = np.array([2, 3, 5])

model = LinearRegression()
model.fit(X, y)

y_pred = model.predict(X)

print("Slope:", model.coef_[0])
print("Intercept:", model.intercept_)
print("SSE:", np.sum((y - y_pred) ** 2))
print("Prediction for x=4:", model.predict([[4]])[0])

plt.scatter(X.ravel(), y, label="Actual data")
plt.plot(X.ravel(), y_pred, label="Best-fit line")
plt.xlabel("X")
plt.ylabel("Y")
plt.legend()
plt.show()
```

## 7. Assumptions

- Linearity: The conditional mean of Y is linear in X.
- Zero conditional mean: Errors have mean zero given X.
- Independent errors: Errors are independent across observations under the classical independent-sample model.
- Homoscedasticity: Errors have constant variance (for conventional standard errors).
- Normality of errors: Useful for exact classical small-sample hypothesis tests, but not required to calculate OLS estimates.

## 8. Advantages and Limitations

| Advantages | Limitations |
|---|---|
| Simple to understand and implement | Sensitive to outliers |
| Easy to interpret coefficients | A straight line may not fit nonlinear relationships |
| Computationally efficient | Violated assumptions can affect inference or estimation |

## 9. Applications

- Predicting house prices
- Predicting sales and revenue
- Studying the relationship between study hours and marks
- Estimating trends in data

## 10. Summary

OLS finds the slope and intercept of a regression line by minimizing the sum of squared residuals. Simple linear regression is the model, while OLS is a method used to estimate its coefficients.

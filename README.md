# MSCS 634 - Lab 4

## Regression Analysis and Regularization Techniques

### Student Information

**Name:** Bishnu Sharma
**Course:** MSCS 634 – Data Mining
**Assignment:** Lab 4

---

## Overview

The objective of this lab is to explore and compare various regression techniques using the Diabetes dataset from sklearn. The lab focuses on understanding how different regression models perform and how regularization techniques help control overfitting and improve model generalization.

---

## Dataset Description

The Diabetes dataset contains **442 instances** with **10 standardized numerical features**, representing different physiological measurements such as age, BMI, and blood pressure.

The target variable represents the **disease progression** one year after baseline.

Key characteristics:

* No missing values
* Features are already standardized
* Suitable for regression analysis

---

## Methodology

The following steps were performed in this lab:

### 1. Data Preparation

* Loaded the dataset using sklearn
* Explored dataset structure and summary statistics
* Verified absence of missing values

---

### 2. Simple Linear Regression

* Used a single feature (**BMI**) to predict disease progression
* Evaluated performance using standard regression metrics
* Visualized regression line

---

### 3. Multiple Linear Regression

* Used all features to build a predictive model
* Compared performance against simple regression
* Visualized predicted vs actual values

---

### 4. Polynomial Regression

* Applied polynomial transformation (degree 2 and 3)
* Compared performance across degrees
* Demonstrated overfitting at higher complexity

---

### 5. Ridge and Lasso Regression

* Implemented regularization techniques:

  * Ridge (L2)
  * Lasso (L1)
* Compared performance with baseline models

#### Regularization Behavior

* Ridge reduces coefficient magnitude but keeps all features
* Lasso can shrink coefficients to zero (feature selection)

#### Effect of Alpha

* Higher alpha → stronger regularization → simpler model
* Lower alpha → weaker regularization → risk of overfitting

---

### 6. Model Evaluation

Models were evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R-squared (R²)

Additionally, **cross-validation** was used to assess model generalization.

---

## Results and Analysis

* **Simple Linear Regression** showed limited performance due to reliance on a single feature
* **Multiple Regression** significantly improved predictive accuracy
* **Polynomial Regression (degree 2)** improved flexibility, but **degree 3 caused overfitting**
* **Ridge Regression** improved model stability and reduced variance
* **Lasso Regression** simplified the model by eliminating less important features
* **Cross-validation results confirmed model consistency and generalization**

---

## Key Insights

* Using multiple features enhances model performance
* Increasing model complexity can lead to overfitting
* Regularization techniques effectively balance bias and variance
* Lasso regression is useful for feature selection
* Cross-validation is essential for reliable performance evaluation

---

## Challenges Faced

* Selecting the appropriate polynomial degree
* Choosing optimal alpha values for Ridge and Lasso
* Balancing model complexity with generalization performance

---

## Conclusion

This lab demonstrates the importance of selecting appropriate regression techniques based on the dataset and problem context. While more complex models can improve performance, they may also introduce overfitting. Regularization techniques such as Ridge and Lasso play a crucial role in improving model reliability and generalization.

---

## Repository Structure

```
MSCS_634_Lab_4_Regression_Analysis/
│
├── MSCS_634_Lab_4_Regression_Analysis.ipynb
├── README.md
```

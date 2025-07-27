# Statistical Modelling and Forecasting using GAMLSS in R

## Introduction

Statistical modelling and forecasting involve creating sample data and using various statistical models to make real-time forecasts based on underlying assumptions. In this project, we analyze three datasets using the **GAMLSS** package in R.

### Datasets Used

1. **BMI Dataset (`dbbmi`)**  
   - Subset from the Fourth Dutch Growth Study  
   - Variables: `age`, `bmi` (7294 observations)  
   - Focus: BMI for boys aged 20 years

2. **Grip Strength Dataset (`grip`)**  
   - English school children  
   - Variables: `grip`, `age` (3766 observations)  
   - Goal: Estimate centile curves by age

3. **House Price Dataset**  
   - Sourced from UK government data (gov.uk/Kaggle)  
   - Variables: `Price`, `Property Type`, `Old/New`, `Duration`, `Town/City`, `District`, `County`, `PPDCategoryType`, `Record Status`  
   - Goal: Predict house prices

---

## 1. BMI Dataset Analysis

### A. Fitting Distributions

Subset taken for age = 20 years:
```r
bmi20 <- subset(dbbmi, age >= 20 & age < 21)
```
14 observations were selected.

#### Distributions Considered
- **Normal**
- **Gamma**
- **Log-normal**
- **Inverse Gaussian**

### B. Choosing the Best Distribution

- AIC (Akaike Information Criterion) was used for model comparison.
- **Lowest AIC** was observed for the **Log-normal distribution** (`AIC = -22.73863`).

### C. Justification

- Log-normal is suited for positive, skewed data like BMI.
- Residuals and QQ plots showed good alignment.
- Best trade-off between model complexity and fit.

### D. Diagnostic Plots

- Histograms, QQ plots, and residual plots were used.
- Log-normal distribution showed symmetry and minimal skewness.

### E. Fitted Parameters (Log-normal Model)

- `mu (location)` = 18.973 (SE = 0.127)
- `sigma (scale)` = exp(-2.06938)
- Global Deviance = 59.0975
- AIC = -22.73863

---

## 2. Grip Strength Dataset Analysis

### A. Model Comparison for Centile Estimation

#### Models Used:
- **BCCG (Box-Cox Cole Green)**
- **BCT (Box-Cox t)**
- **BCPE (Box-Cox Power Exponential)**

### B. Effective Degrees of Freedom
- BCCG: ~4.70
- BCT: ~4.89
- BCPE: ~4.88

### C. GAIC Comparison

| Model | GAIC Score |
|-------|------------|
| BCCG  | 6403.770   |
| BCT   | 6392.523   |
| BCPE  | **6392.523** (Best Fit) |

### D. Centile Plots

Centiles interpreted (for LMS, BCT, and BCPE) as:
- **50th percentile (Median)**: ~50% of values below
- **98th percentile**: ~97.6% of values below

Plots (Figures 11–13) support BCPE's better flexibility.

### E. Residual Diagnostics

| Model | Skewness | Kurtosis | Filliben Corr. |
|-------|----------|----------|----------------|
| LMS   | 0.0075   | 3.6496   | 0.997681       |
| BCT   | -0.0052  | 2.9855   | 0.999680       |
| BCPE  | -0.0016  | 3.1028   | **0.999368**   |

### F. Final Model: **BCPE**

Chosen due to better balance of:
- Centered residuals (mean ≈ 0)
- Low variance
- Strong Filliben correlation
- Handles skewness and variability well

---

## 3. House Price Dataset Analysis

### A. Objective

- Predict **house prices** based on:
  - Property type, location, age, status, etc.
- Answer: _What factors influence house pricing in England and Wales?_

### B. Data Description

- Dataset from Kaggle (UK Government)
- Target variable: `Price`
- Checked for nulls, then created a 20,000-record sample (`mydata`)

### C. Model Fitting

Models Fitted:
- **Normal**
- **Gamma**
- **Log-normal**
- **Generalized Gamma**
- **Box-Cox t (BCT)**

### D. Model Selection via AIC

| Distribution     | AIC        |
|------------------|------------|
| Normal           | 583417.8   |
| Gamma            | 536041.5   |
| Log-normal       | 530458.1   |
| GenGamma         | 530102.3   |
| **Box-Cox t**    | **529173.9** ✅ |

**BCT** has the lowest AIC → Best fit.

### Diagnostics for BCT Model

- **Mean of residuals**: 0.0009
- **Variance**: 0.99999
- **Skewness**: -0.01029
- **Kurtosis**: 3.06073
- **Filliben**: 0.999655

Plots used:
- Residual vs Fitted
- QQ plot
- Scale-Location
- Cook’s Distance

### E. Prediction

Predicted values (top 10):
```r
[1] 187601.9 102078.0 198356.1 182808.5 334810.1 255465.5 198356.1 294752.1 130211.8 197827.6
```

---

## Conclusion

- **BMI Dataset**: Log-normal distribution is best for 20-year-old boys.
- **Grip Strength**: BCPE is best suited for age-based centile estimation.
- **House Prices**: Box-Cox t model provides the most accurate prediction.
- These models were selected based on **AIC/GAIC**, **diagnostic plots**, and **residuals analysis**.
- Forecasting and modelling techniques in R using **GAMLSS** provide a robust framework for diverse data structures and distributions.

---

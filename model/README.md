# 🏥 Medical Insurance Cost Prediction

> *Can we predict how much someone pays for health insurance just by knowing a few things about them?*  
> Turns out — yes, and one factor dominates everything else.

---

## 📌 The Problem

Insurance companies need to estimate medical costs for individuals based on personal attributes. This project builds a predictive model for annual insurance charges using demographic and lifestyle data.

**Features:** `age` · `sex` · `bmi` · `children` · `smoker` · `region`  
**Target:** `charges` (annual medical insurance cost in USD)

---

## 📂 Dataset

| Property | Value |
|---|---|
| Source | [Kaggle — Medical Cost Personal Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance) |
| Rows | 1,338 |
| Columns | 7 |
| Missing values | None |

---

## 🔍 Key Findings from EDA

### 🚬 Smoking is everything

Smokers pay **3–4x more** than non-smokers on average. Nothing else in this dataset comes close. The correlation between smoker status and charges is **0.79** — in data science terms, that's enormous.

### 💥 The dangerous combo: Smoker + Obese (BMI ≥ 30)

BMI alone is a weak predictor. But the moment you combine **smoking + obesity**, charges explode into a completely different range compared to every other group.

### 📈 Age matters, but it's not a straight line

Older people pay more — but the data shows **three distinct cost clusters** across age groups, not a simple gradual increase. Smoker status is what separates those clusters.

### 🌍 Region? Sex? Barely matters.

Region and sex have almost zero correlation with charges. Your zip code and gender won't save you — but putting down the cigarette will.

---

## 📊 Correlation Summary

| Feature | Correlation with Charges |
|---|---|
| 🚬 smoker | **0.79** ← dominant |
| 🎂 age | 0.30 |
| ⚖️ bmi | 0.20 |
| 👶 children | 0.07 |
| 🚻 sex | 0.06 |
| 🌍 region | ~0.04 |

---

## 🤖 Model Results

### Model 1 — OLS Linear Regression (All Features)

| Metric | Value |
|---|---|
| R² | **0.742** |
| Adj. R² | **0.740** |
| RMSE | **$6,105** |
| Mean Charges | $13,270 |
| Error % | ~46% |

**What the coefficients revealed (in real dollars):**

| Feature | Effect on Charges | Significant? |
|---|---|---|
| 🚬 smoker | +$23,650 | ✅ Yes |
| 🎂 age | +$257 per year | ✅ Yes |
| ⚖️ bmi | +$337 per unit | ✅ Yes |
| 👶 children | +$425 per child | ✅ Yes |
| 🚻 sex | -$18 | ❌ No (p=0.96) |
| 🌍 region | ~-$370 to -$810 | ❌ No (p>0.05) |

**Residual plot findings:**

The residual plot revealed two distinct fans — a classic sign of **heteroscedasticity**. The model's errors grow larger as predicted charges increase, and two clusters are visible corresponding to smokers vs non-smokers. This shows OLS struggles to capture the full picture when one feature (smoking) creates such dramatically different charge ranges.

---

### Model 2 — OLS (Significant Features Only)

Dropped `sex` and `region` (p > 0.05) and reran the model.

| Metric | Model 1 | Model 2 |
|---|---|---|
| R² | 0.742 | 0.742 |
| RMSE | $6,105 | $6,113 |

**Verdict:** Virtually identical performance with half the features — confirming that sex and region were never contributing anything meaningful. The simpler model is always preferred when performance is equal.

---

### Model 3 — OLS with Log-Transformed Target

Applied `np.log()` to charges before training to reduce skewness and address heteroscedasticity.

| Metric | Value |
|---|---|
| R² | **0.752** |
| Adj. R² | **0.751** |
| Features used | 4 (all significant) |

**Coefficient interpretation (% change in charges):**

| Feature | Effect |
|---|---|
| 🚬 smoker | +370% to charges |
| 🎂 age | +3.4% per year |
| ⚖️ bmi | +1.1% per BMI unit |
| 👶 children | +9.3% per child |

**Residual plot:** Improved over Model 1 — the two fans flattened out, but a downward slope pattern remained, meaning the model still systematically overestimates low charges and underestimates high ones.

---

## 🏁 Conclusion

All three regression models hit the same wall — **smokers and non-smokers form two completely separate charge populations** that a single regression line cannot cleanly separate regardless of transformation.

| Model | R² | RMSE | Limitation |
|---|---|---|---|
| OLS — all features | 0.742 | $6,105 | heteroscedasticity, two fans |
| OLS — significant only | 0.742 | $6,113 | same issue, fewer features |
| OLS — log transform | 0.752 | — | better fit, slope pattern remains |

**Recommendation:** A tree-based model such as Random Forest would handle this dataset more effectively, as it naturally splits data into groups rather than fitting a single line — making it far better suited for a dataset where one feature (smoking) creates such dramatically different charge ranges.

---

## 🛠️ Tech Stack

- **Python** — pandas, numpy, matplotlib, seaborn, scipy, scikit-learn
- **Environment** — Jupyter Notebook / VS Code

---

## 📁 Project Structure

```
medical-insurance/
│
├── insurance.csv          # Raw dataset
├── model.ipynb            # Full analysis + model notebook
└── README.md
```

---

## 🚀 How to Run

```bash
git clone https://github.com/your-username/medical-insurance.git
cd medical-insurance
jupyter notebook model.ipynb
```

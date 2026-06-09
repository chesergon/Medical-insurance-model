# 🏥 Medical Insurance Cost Prediction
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

# 🚲 Bike Sharing Demand Prediction

This project uses the **Bike Sharing Dataset** from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/bike+sharing+dataset) to build predictive models that forecast daily bike rental counts.

---

## 📊 Dataset

- **Source**: UCI ML Repository (ID = 275)  
- **Files**:
  - `day.csv` → daily rental counts
  - `hour.csv` → hourly rental counts (not used in this project)

**Target variable:**  
- `cnt` → total count of bike rentals (casual + registered)

**Features include:**  
- Season, year, month, weekday, holiday, workingday  
- Weather situation, temperature, humidity, windspeed  

---

## 🎯 Goals

- Load and preprocess the dataset  
- Perform feature engineering:
  - One-hot encoding of categorical variables
  - Polynomial features for continuous variables (`temp`, `atemp`, `hum`, `windspeed`)
- Train and evaluate regression models:
  - Linear Regression
  - Ridge Regression (GridSearchCV tuned)
  - Lasso Regression (GridSearchCV tuned)
  - Random Forest Regressor
  - Gradient Boosting Regressor
- Compare performance metrics (RMSE, R²)  
- Visualize coefficients and feature importance  

---

## 📈 Results

| Model             | RMSE (↓) | R² (↑) |
|-------------------|----------|--------|
| Linear Regression | ~X,XXX   | ~0.6–0.7 |
| Ridge Regression  | ~X,XXX   | ~0.65–0.7 |
| Lasso Regression  | ~X,XXX   | ~0.65–0.7 |
| Random Forest     | ~X,XXX   | ~0.8+   |
| Gradient Boosting | ~X,XXX   | ~0.82–0.85 |

> ⚠️ Exact values may vary depending on preprocessing and random seed, but generally **tree-based models outperform linear models** for this dataset.

---

## 🔍 Key Insights

- Polynomial features improve linear regression by capturing non-linear effects.  
- Ridge stabilizes coefficients, while Lasso performs feature selection.  
- Random Forest captures complex feature interactions and performs better than linear models.  
- Gradient Boosting achieves the highest accuracy, confirming the strength of boosting methods.  

---

## 🚀 Next Steps

- Tune hyperparameters for Random Forest and Gradient Boosting using GridSearchCV.  
- Experiment with **XGBoost** or **LightGBM** for faster boosting.  
- Extend analysis to the **hourly dataset** for finer-grained prediction.  
- Deploy the best model with a dashboard or API (e.g., Streamlit, Flask, or FastAPI).  


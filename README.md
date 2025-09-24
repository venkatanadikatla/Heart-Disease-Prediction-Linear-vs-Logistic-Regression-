# Heart-Disease-Prediction-Linear-vs-Logistic-Regression-
Applying Linear Regression in a classification context** to highlight its limitations, and comparing it against Logistic Regression on the **UCI Heart Disease dataset.
# Heart Disease Prediction: Linear vs Logistic Regression

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/venkatanadikatla/HeartDisease-Linear-vs-Logistic/blob/main/notebooks/01_heart_disease_linear_logistic.ipynb)

> Applying **Linear Regression in a classification context** to highlight its limitations, and comparing it against Logistic Regression on the **UCI Heart Disease dataset**.

---

## 🔎 Summary (TL;DR)
- **Dataset:** UCI Heart Disease (Cleveland) — 303 patient records, 13 attributes.  
- **Target:** Binary classification → 0 = No Disease, 1 = Heart Disease.  
- **Models:**  
  - Linear Regression (threshold at 0.5).  
  - Logistic Regression (probabilistic classifier).  
- **Results:**  
  - Linear Regression: ~85% test accuracy, but higher false negatives.  
  - Logistic Regression: ~88% test accuracy, fewer false negatives, AUC ≈ 0.95.  
- **Takeaway:** Logistic Regression is the correct tool for classification — Linear Regression struggles with probability bounds, outliers, and decision boundaries.

---

## 🎯 Problem
Medical datasets often require reliable binary classification. This project explores whether **Linear Regression can be forced into a classification task**, and contrasts its performance with the standard Logistic Regression model.

---

## 🧠 Approach

1. **Data Preparation**
   - Source: [UCI Heart Disease dataset](https://archive.ics.uci.edu/ml/datasets/heart+Disease).  
   - Missing values dropped (`ca`, `thal`).  
   - Converted 5-class target → binary: 0 (No Disease), 1 (Disease).  
   - One-hot encoding (`cp`, `restecg`, `slope`, `thal`).  
   - Standardization applied to numerical features (`age`, `chol`, `thalach`, `trestbps`, `oldpeak`, `ca`).  
   - Stratified train/test split (80/20).

2. **Linear Regression (misapplied for classification)**
   - Trained on standardized features.  
   - Thresholded continuous predictions at 0.5.  
   - Evaluated with Accuracy, Precision, Recall, F1, MSE, and confusion matrices.  
   - Tested both **all features** and **feature-reduced dataset**.

3. **Logistic Regression (baseline classifier)**
   - Balanced class weights (`class_weight='balanced'`).  
   - Solver: `liblinear`; max_iter = 1000.  
   - Evaluated with Accuracy, Confusion Matrix, ROC Curve, and AUC.

---

## 📈 Results

### Linear Regression (all features)
- Train Accuracy: **87.8%**, Test Accuracy: **85%**.  
- Confusion Matrix (Test):  
  - TN = 29, TP = 22, FP = 3, FN = 6.  
- False negatives (missed disease cases) relatively high.  
- MSE: Train ≈ 0.116, Test ≈ 0.097.

### Linear Regression (feature removal)
- Test Accuracy: **83.3%**.  
- Slightly worse generalization; FN increased to 7.  
- No real benefit from dropping weakly correlated features.

### Logistic Regression
- Train Accuracy: **85.2%**, Test Accuracy: **88.3%**.  
- Confusion Matrix (Test):  
  - TN = 29, TP = 24, FP = 3, FN = 4.  
- **Fewer false negatives** → safer for medical settings.  
- ROC AUC ≈ **0.95** → excellent classifier.

---

## 📊 Visuals
Place in `reports/figures/`:

- `linear_reg_confusion.png`  
- `logistic_reg_confusion.png`  
- `roc_curve_logistic.png`  

Embed like:
```markdown
![Linear Regression Confusion Matrix](reports/figures/linear_reg_confusion.png)  
![Logistic Regression Confusion Matrix](reports/figures/logistic_reg_confusion.png)  
![ROC Curve](reports/figures/roc_curve_logistic.png)  

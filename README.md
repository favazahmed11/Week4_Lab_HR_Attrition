# Week 4 Lab - HR Attrition
UE23CS352A: Machine Learning

## 📂 Contents
- `Week4_Lab_HR_Attrition.ipynb` → Jupyter Notebook with preprocessing, manual grid search, GridSearchCV, and evaluation.
- `PES2UG23CS190_FAVAZ_LAB4.pdf` → Formal lab report with screenshots, analysis, and results.
- `WA_Fn-UseC_-HR-Employee-Attrition.csv` → Dataset used for training and testing.

## 📊 Dataset
- **Name**: HR Employee Attrition
- **Target Variable**: Attrition (Yes → 1, No → 0)
- **Class Balance**: ~16% attrition, ~84% no attrition

## 🔎 Models Tuned
- Decision Tree (criterion, max_depth, min_samples_split)
- kNN (n_neighbors, weights, p)
- Logistic Regression (C, solver, penalty)

## ✅ Results
- **Best Model**: Logistic Regression
- **ROC AUC ≈ 0.84**  
- Decision Tree ≈ 0.70  
- kNN ≈ 0.73  

Manual Grid Search and GridSearchCV produced nearly identical results.

## 📌 Conclusion
Logistic Regression performed best in predicting attrition.  
This lab demonstrated the importance of pipelines, cross-validation, and hyperparameter tuning.

---

# Project 5 – Employee Attrition Prediction

## 📌 Project Overview

This project aims to predict **employee attrition (resign vs stay)** using supervised machine learning, with a strong focus on **business impact** through **threshold tuning** and **cost‑sensitive evaluation**. The final goal is not only high model performance, but also **actionable HR recommendations**.

---

## 🎯 Business Problem

Employee attrition causes:

* High replacement & training cost
* Loss of experience and productivity
* Disruption to team performance

**Objective:**
Identify employees at high risk of resigning early so HR can take **preventive actions**.

---

## 📊 Dataset

* Type: Public HR Attrition Dataset
* Target Variable: `Attrition` (1 = Resign, 0 = Stay)
* Features include:

  * Demographics
  * Job role & satisfaction
  * Compensation
  * Work-life balance

---

## 🧼 Data Preprocessing

Steps performed:

1. Handling missing values
2. Encoding categorical features
3. Feature scaling (StandardScaler)
4. Train–test split

---

## 🤖 Model Used

* **Logistic Regression** (baseline, interpretable)

Why Logistic Regression?

* Easy to interpret coefficients
* Suitable for HR decision-making
* Works well with binary classification

---

## 📈 Model Evaluation

### Default Threshold (0.5)

* Accuracy
* Precision / Recall
* ROC-AUC

### Threshold Tuning

* Tested multiple thresholds
* Selected threshold based on:

  * Recall for Attrition class
  * Business cost consideration

### Cost-Sensitive Evaluation

Assumption:

* False Negative (missed resign) is **more expensive** than False Positive

Custom cost function applied to choose optimal threshold.

---

## 🔍 Model Interpretation & Analysis

### Correlation Heatmap

![Corellation_heatmap](models/plots/correlation_heatmap.png)

Before interpreting model coefficients, a **correlation heatmap** was analyzed to:

* Detect multicollinearity between features
* Ensure coefficient interpretation remains reliable
* Support feature selection decisions

Highly correlated features were carefully reviewed to avoid misleading interpretations.

### Key Coefficients (Logistic Regression)

Features with **positive coefficient** increase attrition risk:

* Low Job Satisfaction
* High Overtime
* Low Monthly Income
* Poor Work-Life Balance

Features with **negative coefficient** reduce attrition risk:

* Higher Job Level
* Longer Tenure
* High Environment Satisfaction

> Interpretation example:
> Holding other variables constant, employees with frequent overtime are significantly more likely to resign.

---

## 🧠 Business Insights

1. Attrition is **not random** — it is strongly linked to job satisfaction and workload.
2. Compensation alone is insufficient without good work-life balance.
3. Early-stage employees are more vulnerable to resigning.

---

## 🚀 Action Recommendations

### HR Interventions

* Monitor employees with high predicted attrition probability
* Reduce overtime for high-risk employees
* Improve onboarding & mentoring for new hires

### Policy Level

* Review workload distribution
* Enhance employee engagement programs
* Introduce early warning dashboard using this model

---

## 📦 Project Structure

```
project_attrition_prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── models/
│   ├── scaler.pkl
│   └── logistic_regression_model.pkl
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_modeling.ipynb
│   └── 04_evaluation.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── modeling.py
│   └── evaluation.py
│
├── README.md
└── requirements.txt
```

---

## ✅ Conclusion

This project demonstrates how machine learning can support **strategic HR decisions**, not just prediction accuracy. By combining:

* Interpretability
* Threshold tuning
* Cost-sensitive evaluation

The model becomes **business-ready**, not just technically correct.

---

## 👤 Author

**MUHAMMAD BARIKLY AL BARI**
Aspiring Data Analyst & Machine Learning Practitioner

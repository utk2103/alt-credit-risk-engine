# 🏦 Alternative Credit Risk Engine 

## 📌 Overview

This project implements an **end-to-end credit risk scoring engine** designed for **NBFC / fintech underwriting use-cases**, focusing on **thin-file and new-to-credit customers**.

The system predicts **Probability of Default (PD)** for loan applicants by combining **traditional credit attributes** with **alternative behavioral and transaction-based signals**, and translates model outputs into **business-ready risk bands**.

> The project mirrors real-world credit workflows used by fintechs like FinBox, including feature engineering, scorecard modeling, explainability, and decisioning logic.

---

## 🎯 Business Problem

Traditional bureau-based credit scoring struggles with:

* New-to-credit customers
* Gig economy & informal income profiles
* Limited or noisy credit history

**Objective:**

> Build a transparent, explainable credit risk model that improves default prediction while remaining regulator-friendly and business interpretable.

---

## 🧠 Solution Approach

### Key Components

* **Application Scorecard** using Logistic Regression
* **Alternative Data Feature Engineering**
* **Risk Banding & Decision Rules**
* **Model Explainability**
* **Business-focused evaluation metrics**

---

## 📊 Target Definition

* **Bad (1):** Customer defaults (DPD ≥ 30) within the performance window
* **Good (0):** No default within the defined horizon

This setup aligns with standard **NBFC underwriting definitions**.

---

## 🧩 Data Description

### Data Sources

* Public loan-level data (inspired by Lending Club–style datasets)
* Simulated alternative data to reflect real NBFC ingestion pipelines

### Feature Categories

| Category        | Examples                               |
| --------------- | -------------------------------------- |
| Demographic     | Age, location stability                |
| Financial       | Income, loan-to-income ratio           |
| Credit Behavior | Past delinquencies, inquiries          |
| Transactional   | Avg monthly balance, volatility        |
| Behavioral      | Salary consistency, spending stability |

📌 Alternative features are **engineered**, not raw — reflecting industry practice.

---

## ⚙️ Feature Engineering Highlights

* Credit Utilization Ratio
* Income Stability Index
* Transaction Volatility Score
* Payment Behavior Flags
* Location Stability Metrics

These features are designed to improve **rank ordering**, not just raw accuracy.

---

## 🧪 Modeling Techniques

### Models Implemented

| Model               | Purpose                      |
| ------------------- | ---------------------------- |
| Logistic Regression | Primary production scorecard |
| Decision Tree       | Rule-based intuition         |
| Random Forest       | Performance benchmarking     |

📌 Logistic Regression is prioritized due to **interpretability, stability, and regulatory acceptance**.

---

## 📈 Evaluation Metrics

Accuracy is **not** used as the primary metric.

| Metric           | Purpose          |
| ---------------- | ---------------- |
| AUC-ROC          | Rank ordering    |
| KS Statistic     | Separation power |
| Gini Coefficient | Credit standard  |
| Precision@K      | Top-risk capture |
| PSI              | Model stability  |

---

## 🔍 Model Explainability

Explainability is a first-class requirement.

* Coefficient interpretation (Logistic Regression)
* Feature importance ranking
* SHAP value analysis (optional)

Example Insight:

> Higher transaction volatility increases default odds even for customers with similar income levels.

---

## 🏷️ Risk Bands & Decisioning

Model scores are converted into **business-ready risk bands**:

| Risk Band   | PD Range | Action        |
| ----------- | -------- | ------------- |
| Low Risk    | < 3%     | Auto-approve  |
| Medium Risk | 3–7%     | Manual review |
| High Risk   | > 7%     | Reject        |

📌 Demonstrates separation between **modeling** and **decision logic**, as done in production systems.

---

## ☁️ Engineering & Tooling

* **Python:** pandas, numpy, scikit-learn, matplotlib, shap
* **SQL:** feature extraction & aggregation
* **Version Control:** Git
* **Cloud Exposure:** AWS S3 (data & artifacts)

---

## 🗂️ Project Structure

```
alt-credit-risk-engine/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_model_training.ipynb
│   └── 04_business_insights.ipynb
│
├── src/
│   ├── data_cleaning.py
│   ├── feature_engineering.py
│   ├── train_model.py
│   ├── evaluate_model.py
│   └── explainability.py
│
├── sql/
│   └── feature_queries.sql
│
├── requirements.txt
└── README.md
```

---

## 🚀 How to Run

```bash
# Install dependencies
pip install -r requirements.txt

# Run feature engineering
python src/feature_engineering.py

# Train model
python src/train_model.py

# Evaluate performance
python src/evaluate_model.py
```

---

## 📌 Key Learnings & Takeaways

* Credit risk modeling is **business-driven**, not model-driven
* Feature engineering has more impact than complex algorithms
* Explainability and stability are critical for adoption
* Risk score ≠ approval decision



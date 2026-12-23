# 🛡️ ChurnShield: Customer Churn Prediction

![Python](https://img.shields.io/badge/Python-blue?logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-green)
![SHAP](https://img.shields.io/badge/SHAP-purple)
![Streamlit](https://img.shields.io/badge/Streamlit-red?logo=streamlit&logoColor=white)
[![Live](https://img.shields.io/badge/Live-Streamlit-red?logo=streamlit&logoColor=white)](https://churnshield-bynishi.streamlit.app/)

**ChurnShield** is an end-to-end machine learning system that predicts customer churn in the telecom industry and explains *why* each prediction was made using SHAP explainability — enabling targeted, data-driven retention strategies.

👉  **[Try the Live App](https://churnshield-bynishi.streamlit.app/)**

---

## ✨ Features

- **3-model comparison** — Logistic Regression, Random Forest, XGBoost
- **Feature engineering** — 4 domain-motivated features beyond raw data
- **SHAP explainability** — Global importance + per-prediction attribution
- **Interactive Streamlit UI** — Loyalty gauge, SHAP bar chart, clean sidebar inputs
- **Auto-calculated total charges** — No manual entry needed

---

## 🧠 How It Works

```
Data & Prediction Pipeline:

Customer Data → Preprocessing & Feature Engineering → XGBoost Model → Churn Probability

Interpretability Pipeline (SHAP):

XGBoost Model + Input Features → SHAP Explainer → Shapley Values → Customer-level Feature Attribution
```

1. **Input** — Enter customer demographics, services, and billing details
2. **Prediction** — XGBoost outputs a churn probability (0–100%)
3. **Loyalty Score** — Visual gauge showing retention likelihood
4. **SHAP Explanation** — Bar chart showing which features drove the prediction and in which direction

---

## 📊 Results

| Model                        | Accuracy | ROC-AUC | F1 (Churn) | Churn Recall |
|------------------------------|----------|---------|------------|--------------|
| Logistic Regression          | 80.1%    | 0.846   | 0.581      | 52.1%        |
| Random Forest                | 80.5%    | 0.847   | 0.583      | 51.3%        |
| **XGBoost (threshold=0.43)** ✅ | **75.5%** | **0.837** | **0.631** | **78.9%** |

> LR/RF achieve higher accuracy but miss ~48% of churners. XGBoost is deployed because **churn recall matters most** — catching a churner is more valuable than avoiding a false retention offer. Threshold tuned from default 0.5 to 0.43 to optimise F1 on the minority churn class.
>

---

## 📈 Dataset

**IBM Telco Customer Churn** — [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- 7,043 customers | 20 features | ~26.5% churn rate
- Features: demographics, services subscribed, contract type, billing info

---

## 📁 Project Structure

```
churnshield/
├── .streamlit/
│   └── config.toml         
├── notebooks/
│   ├── assets/              
│   │   ├── confusion_matrix.png
│   │   ├── eda_plots.png
│   │   ├── model_comparison.png
│   │   ├── roc_curves.png
│   │   ├── shap_beeswarm.png
│   │   ├── shap_dependence.png
│   │   └── shap_importance.png
│   ├── models/              
│   │   ├── churnshield_model.pkl
│   │   └── model_columns.pkl
│   ├── ChurnShield_Training.ipynb
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── .gitignore               
├── README.md                
├── requirements.txt         
└── streamlit_app.py         
```

---

## 🚀 Run Locally

```bash
git clone https://github.com/nishi-0212/churnshield.git
cd churnshield
pip install -r requirements.txt
streamlit run streamlit_app.py
```

To retrain the model:
1. Download [Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
2. Place CSV in the project root
3. Open and run `notebooks/ChurnShield_Training.ipynb`

---

## 🔧 Tech Stack

### 🧩 Languages
![Python](https://img.shields.io/badge/Python-blue?logo=python&logoColor=white)

### 🧠 Machine Learning & Deep Learning
![XGBoost](https://img.shields.io/badge/XGBoost-green)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-orange?logo=scikitlearn&logoColor=white)

### 🔍 Explainable AI (XAI)
![SHAP](https://img.shields.io/badge/SHAP-purple)

### 📊 Data & Storage
![Pandas](https://img.shields.io/badge/Pandas-purple?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-yellow)
![Seaborn](https://img.shields.io/badge/Seaborn-lightblue)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)

### 🧰 Tools & Deployment
![Streamlit](https://img.shields.io/badge/Streamlit-red?logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-orange?logo=jupyter&logoColor=white)

| Layer | Tools |
|-------|-------|
| ML Models | XGBoost, Scikit-learn |
| Explainability | SHAP |
| Data | Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn, Plotly |
| App | Streamlit |
| Export | Joblib |

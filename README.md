# 🚖 From Static to Smart: Prediction of Dynamic Ride Fares for Ride-Hailing Services

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?style=flat&logo=scikit-learn)
![CatBoost](https://img.shields.io/badge/CatBoost-Gradient%20Boosting-yellow?style=flat)
![SHAP](https://img.shields.io/badge/SHAP-Explainability-green?style=flat)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-orange?style=flat&logo=googlecolab)

> **DS 3003 / ST 3082 - Data Analysis Project 03 | University of Colombo**  
> Group 05 - Vidura Gunawardana · Dinusha Priyashan · Manushi Pathirana

---

## 📌 Project Overview

Modern ride-hailing platforms rely on **dynamic pricing** to balance real-time demand and supply. This project transitions a ride-sharing service from a **static, duration-only pricing model** to a **smart, data-driven dynamic pricing system** that responds to real-time market conditions.

Two key outcomes were modelled:
- 💰 **Adjusted Ride Cost** - predicted fare based on dynamic demand-supply conditions
- 📈 **Profit Percentage** - percentage change in profit compared to the historical static pricing system

---

## 🗂️ Dataset

| Property | Details |
|---|---|
| **Source** | [Kaggle — Dynamic Pricing Dataset](https://www.kaggle.com/datasets/arashnic/dynamic-pricing-dataset/data) |
| **Records** | 1,000 ride observations |
| **Variables** | 10 (6 numerical, 4 categorical) |
| **Key Features** | Number of Riders, Number of Drivers, Expected Ride Duration, Vehicle Type, Location Category, Customer Loyalty Status, Time of Booking |

---

## ⚙️ Methodology

### 1. Data Preprocessing
- Checked for missing values, duplicates, and data type issues -  none found
- All variables were in appropriate formats for modelling

### 2. Feature Engineering
Two custom response variables were engineered:
> 📖 Reference: [Dynamic Pricing Strategy using Python | Aman Kharwal](https://amanxai.com/2023/06/26/dynamic-pricing-strategy-using-python/#google_vignette)


**Adjusted Ride Cost:**
```
Adjusted Ride Cost = Historical Cost × max(Demand Multiplier, 0.8) × min(Supply Multiplier, 0.8)
```

**Profit Percentage:**
```
Profit Percentage = ((Adjusted Cost − Historical Cost) / Historical Cost) × 100
```

Demand and Supply Multipliers were derived from the 25th and 75th percentiles of rider and driver counts, with thresholds of ±20% to prevent extreme price fluctuations.

### 3. Outlier Detection
- **Univariate:** IQR method — retained meaningful outliers reflecting real surge conditions
- **Multivariate:** Isolation Forest - identified 50 outliers (5%); retained to capture peak market scenarios

### 4. Dimensionality Assessment
- **FAMD** (Factor Analysis for Mixed Data) applied to mixed variable types
- All 7 components needed to explain 95% variance -  all features contribute significantly
- K-Means clustering showed no strong natural groupings (silhouette scores ~0.10 - 0.12)

### 5. Multicollinearity Analysis
- Moderate correlation (~0.62) between Number of Riders and Number of Drivers - expected and acceptable
- GVIF values ranged 1–4 - multicollinearity not a significant issue

### 6. Exploratory Data Analysis
- **Expected Ride Duration** - strongest positive predictor of fare (Spearman ρ = 0.745)
- **Vehicle Type** -  significant impact; Premium rides cost more (p = 0.008)
- **Number of Drivers** - strong negative relationship with profit percentage
- Location Category, Customer Loyalty Status, and Time of Booking showed no statistically significant effect

### 7. Modelling Pipeline
All models trained with:
- Standardisation of numerical features
- One-hot encoding for nominal categorical features
- Ordinal encoding for ordinal features (Vehicle Type, Customer Loyalty Status)
- K-fold cross-validation + hyperparameter tuning

Models evaluated: **Linear Regression, Ridge, Lasso, Elastic Net, Decision Tree, Random Forest, Gradient Boosting, CatBoost**

---

## 📊 Results

### Adjusted Ride Cost Prediction

| Stage | Best Model | Test R² | Test RMSE |
|---|---|---|---|
| EDA-based features | Random Forest | 0.7257 | $243.25 |
| All features | Gradient Boosting | 0.8812 | $160.06 |
| SHAP-selected features | **CatBoost** | **0.9070** | **$141.60** |

**SHAP Top Predictors:** Expected Ride Duration > Number of Drivers > Number of Riders

### Profit Percentage Prediction

| Stage | Best Model | Test R² | Test RMSE |
|---|---|---|---|
| EDA-based features | Gradient Boosting | 0.9975 | 4.19 |
| All features | Gradient Boosting | 0.9948 | 6.00 |
| SHAP-selected features | **CatBoost** | **0.9995** | **1.92** |

**SHAP Top Predictors:** Number of Drivers > Number of Riders

---

## 🔍 Key Findings

- **Expected Ride Duration** is the primary driver of ride cost — longer rides cost significantly more
- **Number of Drivers** is the dominant factor for profitability — fewer drivers = higher profit margins
- **Vehicle Type** significantly influences fare; Premium rides show clearly higher costs than Economy
- **Location, Loyalty Status, and Time of Booking** had no statistically significant effect on pricing
- CatBoost with SHAP-selected features consistently outperformed all other models

---

## 🚀 Final Product — SurgePredict.ai

A live web dashboard providing:
- **Real-time fare estimations** based on current rider and driver counts
- **Profit margin analytics** for business decision-making
- Built with React and TypeScript, connected to a backend ML API

🔗 [View SurgePredict.ai](https://surge-pricing-dashboard-frontend.vercel.app/#/rides)

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| ML Models | Scikit-learn, CatBoost |
| Explainability | SHAP |
| Dimensionality | Prince (FAMD) |
| Statistics | SciPy, Scikit-posthocs |
| Data | Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Environment | Google Colab |

---

## 💻 Google Colab Notebook
 
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1ixmNf58mEoJwoM9Hw_xfiXoJ_GZI6ajj?usp=sharing)
 
Click the badge above to open and run the full project notebook in Google Colab.

---

## 📁 Repository Structure

```
├── data/
│   └── dynamic_pricing.csv          # Dataset from Kaggle
├── notebooks/
│   └── dynamic_ride_fares.ipynb     # Full analysis notebook
├── reports/
│   ├── Full_Report.pdf              # Complete project report
│   └── Presentation.pdf            # Project presentation slides
├── README.md
```

---

## 👥 Team

| Name | Student ID |
|---|---|
| Vidura Gunawardana | s16655 |
| Dinusha Priyashan | s16798 |
| Manushi Pathirana | s16859 |

---

## 📚 References

- Dey, R. (2025). Dynamic Pricing Adoption Rates by Industry. WinSavvy.
- Lei, Z. & Ukkusuri, S.V. (2023). Scalable reinforcement learning approaches for dynamic pricing in ride-hailing systems. *Transportation Research Part B*, 178, 102848.
- Kharwal, A. (2023). Dynamic Pricing Strategy using Python. AmanXai.
- Conor O'Sullivan (2024). Isolation Forest Guide. DataCamp.

---

> *This project was completed as an academic assignment for DS 3003 / ST 3082 at the University of Colombo. Results are for educational purposes.*

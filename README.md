# 📊 Project HELP: AI-Powered Strategic Humanitarian Aid Allocation

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Latest-orange.svg)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Project Overview
This project optimizes the allocation of a **$10 million humanitarian fund** for the NGO **HELP International**. By leveraging machine learning, we categorize 167 countries based on socio-economic and health factors to identify those in dire need of financial support.

The project transitions from **Unsupervised Learning (K-Means Clustering)** to identify natural country groupings, into **Supervised Learning (Logistic Regression)** to create an automated, high-precision decision-support system.

## 🛠️ Technical Workflow
1. **Exploratory Data Analysis (EDA):** Analyzed correlations between child mortality, GDP, and health spending.
2. **Dimensionality Reduction (PCA):** Reduced feature complexity while retaining 95% of data variance.
3. **Clustering (K-Means):** Segmented countries into 4 distinct groups: *Emergency, At-Risk, Stable, and Developed*.
4. **Supervised Classification:** Trained a **Logistic Regression** model (optimized via GridSearchCV) to predict country status with extreme reliability.

## 📈 Key Results & Insights

### 🌍 Global Impact Map
The model successfully identified the "Emergency" zone, primarily focusing on regions with high child mortality and low income.

> **Clusters Identified:**
> * 🔴 **Emergency:** Priority for immediate aid.
> * 🟠 **At-Risk:** Under observation for future support.
> * 🟡 **Stable:** Economically self-sufficient.
> * 🟢 **Developed:** High-income nations.

### 🧪 Model Performance
Validated via **LazyPredict**, the final model achieved the following metrics:
- **Accuracy:** `97.06%`
- **Emergency Recall:** `100%` (Zero tolerance for missing a country in crisis)
- **Log-Loss:** `0.1877` (High mathematical confidence in predictions)

### 🧠 Explainable AI (XAI)
Our model is transparent. The coefficients show that **Child Mortality** is the strongest driver for "Emergency" classification, while **GDPP** and **Income** are the strongest indicators for national stability.

## 🚀 How to Run
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/emrezorlu1239/Project-HELP-AI-Powered-Strategic-Humanitarian-Aid-Allocation.git](https://github.com/emrezorlu1239/Project-HELP-AI-Powered-Strategic-Humanitarian-Aid-Allocation.git)
## Author: Emre Zorlu
## Data Source: HELP International Country Data
## Tools: PCA, K-Means, Logistic Regression, GridSearchCV, LazyPredict 

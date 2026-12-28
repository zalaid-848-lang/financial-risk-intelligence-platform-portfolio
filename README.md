# Financial Risk Intelligence Platform (FRIP)

An integrated financial risk analytics and machine learning platform combining **Credit Risk, Fraud Detection, and Anti-Money Laundering (AML)** capabilities.

FRIP demonstrates end-to-end financial risk modelling workflows, from data preparation and feature engineering to model development, evaluation, risk scoring, and business intelligence dashboards.

## Project Modules

### 1. Credit Risk
- Credit default prediction using XGBoost.
- Data preprocessing and feature engineering.
- Model evaluation and risk scoring.
- Power BI credit risk monitoring dashboard.

### 2. Fraud Detection
- Transaction fraud detection using PySpark.
- Random Forest classification.
- Imbalanced classification and fraud-risk scoring.
- Power BI fraud monitoring dashboard.

### 3. Anti-Money Laundering (AML)
- Account-level suspicious activity analysis.
- PySpark Gradient-Boosted Tree classification.
- Risk scoring and account segmentation.
- Power BI AML monitoring dashboard.

**Data note:** AML modelling uses synthetic data for demonstration and portfolio purposes. It does not represent real money laundering cases.

## Technology Stack

| Area | Technologies |
|---|---|
| Programming | Python, SQL |
| Big Data | PySpark |
| Machine Learning | XGBoost, Random Forest, Gradient-Boosted Trees |
| Platforms | Microsoft Fabric, Databricks |
| Visualization | Power BI |
| Version Control | Git, GitHub |

## Repository Structure

```text
FRIP-Portfolio/
├── dashboards/
│   ├── Fraud Monitor.pbix
│   ├── FRIP_AML_Monitoring_Dashboard.pbix
│   └── FRIP_Credit_Risk_Dashboard.pbix
├── docs/
│   └── FRIP_Architecture.md
├── models/
│   ├── FRIP_AML_GBT_Model_Backup.zip
│   ├── FRIP_Credit_Risk_Preprocessing.zip
│   ├── FRIP_Credit_Risk_XGBoost.json
│   └── fraud_random_forest_v1_backup.zip
├── notebooks/
│   ├── FRIP_AML_Modelling.ipynb
│   ├── FRIP_Credit_Risk_Model.ipynb
│   └── FRIP_Fraud_Detection.ipynb
├── .gitignore
└── README.md
```

## Project Status

- [x] Credit Risk modelling
- [x] Fraud Detection modelling
- [x] AML modelling
- [x] Power BI dashboards
- [x] Local project backup
- [ ] Public GitHub release and documentation review

## Purpose

This project is designed as a financial analytics portfolio demonstrating practical applications of machine learning, big data processing, risk modelling, and business intelligence in financial services.

---

**Disclaimer:** This is an educational and portfolio project, not a production financial crime detection or credit decision system.

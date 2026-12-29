# Financial Risk Intelligence Platform (FRIP)

## Project Overview
Integrated platform for Credit Risk, Fraud Detection, and AML.

## Core Modules

### 1. Credit Risk
- Dataset: Home Credit Default Risk
- Objective: Predict borrower payment difficulties.
- Model: XGBoost
- Status: Credit risk modelling, evaluation, scoring, and Power BI dashboard completed.

### 2. Fraud Detection
- Dataset: Credit Card Fraud
- Objective: Identify potentially fraudulent transactions.
- Status: Modelling pipeline and dashboard developed.

### 3. Anti-Money Laundering (AML)
- Dataset: IBM AMLSim synthetic banking data
- Objective: Identify suspicious account behaviour.
- Model: Gradient Boosted Trees (GBT)
- Status: Modelling, scoring, and Power BI dashboard developed.

## Technology Stack
Python, PySpark, Microsoft Fabric, Databricks, SQL, Power BI, Git, GitHub.

## Platform Architecture
Data Sources -> Data Preparation -> Feature Engineering -> Machine Learning -> Risk Scoring -> Power BI Dashboards.

## Important Note
AMLSim uses synthetic data. Model predictions indicate potential risk, not confirmed money laundering.

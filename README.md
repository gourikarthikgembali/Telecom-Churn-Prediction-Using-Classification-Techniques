# Telecom Churn Case Study — Predictive Analytics (Classification)

This project builds a data-driven churn prediction solution for a telecom operator, focusing on **high‑value customers** across a four‑month window (Good → Action → Churn phases). The goal is to identify likely churners early and surface the drivers of churn to enable targeted retention actions.

## Objectives
- Detect customers at **high risk of churn** in the Action phase so retention teams can intervene.
- Quantify and explain **key churn drivers** (usage, ARPU, recharges, roaming, data consumption, packs).
- Provide **actionable recommendations** to reduce churn and improve customer lifetime value.

## Project Workflow
- **Data understanding**: Load train/test datasets; profile 170+ variables (voice, data, recharge, ARPU, roaming, packs).
- **Data preparation**: Missing value handling, type fixes, scaling/standardization, class imbalance treatment.
- **Feature selection**: RFE/PCA and domain‑guided pruning to focus on informative signals.
- **Modeling**: Train/evaluate classification models (e.g., Logistic Regression, Tree/Ensemble, SVM, XGBoost) and tune hyperparameters.
- **Evaluation**: Use accuracy alongside ROC‑AUC, precision/recall, confusion matrix—aligned to business objectives.
- **Insights & actions**: Summarize top drivers and map them to retention levers.

## Key Insights (Typical Patterns)
- **Behavior shifts** (drop in usage/recharge intensity, rising complaints/roaming anomalies) in the Action phase anticipate churn.
- **ARPU and data volume** changes, plus reduced pack activity (night/2G/3G, sachet/monthly), are strong early signals.
- **Recharge patterns** (frequency/amount, last‑day recharge) and **onnet/offnet usage mix** often differentiate churners vs. non‑churners.

## Deliverables
- Cleaned, curated feature set for churn modeling.
- Best performing model with metrics and thresholds.
- Driver analysis and prioritized **retention playbook**.

## Recommended Actions
- Proactive offers for customers showing **early usage/recharge decline**.
- **Pack re‑engagement** (data/night/roaming) and tailored discounts for at‑risk segments.
- **Service quality** follow‑ups for circles/apps showing sudden deterioration.

Maintainer: Gouri Karthik Gembali
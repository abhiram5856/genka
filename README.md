# genka – ML-Based Business Viability Modeling System

genka is a machine learning project designed to model startup profitability 
and business viability using structured financial features and NLP signals.

This project focuses on demonstrating applied ML skills for 
Data Science / AIML internships.

---

## Project Objective

To build a decision-support modeling system that:

- Predicts monthly profit (Regression)
- Classifies business viability (Multi-class Classification)
- Extracts signal from business descriptions (NLP)
- Evaluates model performance using appropriate metrics

---

## ML Tasks Implemented

### 1. Regression – Profit Prediction
- Target: monthly_profit
- Models: Linear Regression, Ridge/Lasso
- Metrics: R², RMSE, MAE

### 2. Classification – Business Viability
- Target: viability_label
- Models: Logistic Regression, Random Forest
- Metrics: Precision, Recall, F1-score, Confusion Matrix

### 3. NLP – Idea Signal Extraction
- Text preprocessing
- TF-IDF vectorization
- Feature integration with numeric variables

---

## Dataset

The dataset is synthetically generated with realistic assumptions 
about startup cost structure, pricing, marketing, and demand sensitivity.

All assumptions are documented in:
ml/01_data_generation.ipynb

---

## Repository Structure

- 01_data_generation.ipynb → Synthetic data creation
- 02_eda.ipynb → Exploratory Data Analysis
- 03_regression_models.ipynb → Profit modeling
- 04_classification_models.ipynb → Viability classification
- 05_nlp_features.ipynb → Text feature modeling
- evaluation_summary.md → Final performance analysis

---

## Key Learning Focus

- Feature engineering
- Model comparison
- Evaluation metrics
- Data reasoning
- Explainability

---

## Status

Phase 1 – Internship-focused MVP

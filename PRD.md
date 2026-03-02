# Product Requirements Document (PRD)
## Project: genka
## Phase 1 – Internship MVP

---

## 1. Problem Statement

Early-stage founders often make financial decisions without 
data-driven modeling of profitability or viability. 

The objective of Phase 1 is not product deployment, 
but to demonstrate structured machine learning 
modeling for financial decision support.

---

## 2. Phase 1 Scope

Phase 1 focuses exclusively on:

- Dataset design and generation
- Feature engineering
- Regression modeling
- Classification modeling
- Basic NLP integration
- Proper evaluation and interpretation

No UI or deployment is included in this phase.

---

## 3. ML Tasks

### 3.1 Regression Task

Objective:
Predict monthly_profit.

Inputs:
- fixed_cost
- variable_cost_per_unit
- price_per_unit
- expected_customers
- marketing_spend
- engineered financial ratios

Models:
- Linear Regression
- Ridge / Lasso

Evaluation:
- R²
- RMSE
- MAE

---

### 3.2 Classification Task

Objective:
Classify viability_label:
- Feasible
- Risky
- Not Viable

Models:
- Logistic Regression
- Random Forest

Evaluation:
- Precision
- Recall
- F1-score
- Confusion Matrix

---

### 3.3 NLP Task

Objective:
Extract structured signal from business idea descriptions.

Approach:
- Text cleaning
- TF-IDF vectorization
- Combine text features with numeric features

---

## 4. Data Strategy

- Synthetic dataset with realistic financial assumptions
- Explicit feature definition
- Clear target variable logic
- Reproducible generation

---

## 5. Success Criteria

The project is successful if:

- Models are trained correctly
- Metrics are interpreted correctly
- Assumptions are documented
- Limitations are acknowledged
- The author can confidently explain modeling decisions

---

## 6. Non-Goals (Phase 1)

- Deployment
- API integration
- UI development
- Advanced deep learning
- Real-world data scraping

---

## 7. Future Expansion (Phase 2)

- Pricing sensitivity modeling
- Scenario simulation
- Risk aggregation engine
- Model comparison dashboard
- Deployment pipeline

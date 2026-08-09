# Predictive Analysis of Breast Cancer Recurrence or Metastasis Using Multi-Omics Data

End-to-end Data Science case study integrating clinical and transcriptomic data for leakage controlled predictive modeling, model validation and survival analysis.

**1,904 Patients | 500+ Features | 5 Classification Models | ~70% Test Accuracy | ~75% ROC-AUC | Cox Survival Analysis**

---

## Project Overview

This project develops an end-to-end multi-omics analytical workflow combining clinical and transcriptomic data to investigate breast cancer recurrence/metastasis risk and patient survival.

The workflow covers data consolidation, Multi Omics integration, exploratory analysis, leakage controlled machine learning, model validation, subgroup assessment, probability calibration and multivariable survival analysis.

The project is designed as an analytical proof-of-concept and demonstrates how high dimensional healthcare data can be transformed into a structured predictive and survival analysis workflow.

---

## Business Problem

Breast cancer outcomes are influenced by a combination of clinical characteristics, treatment history and molecular information.

Clinical data provides information such as:

- age at diagnosis
- tumor stage
- tumor size
- lymph-node involvement
- histologic grade
- treatment history
- survival outcomes

Transcriptomic data adds patient level gene-expression information that may contain additional predictive signal.

The objective was to integrate these data sources and evaluate whether clinical and molecular information could support:

- recurrence/metastasis risk classification
- comparison of multiple machine learning approaches
- identification of clinically relevant predictive patterns
- survival risk analysis

[View detailed business problem](docs/business_problem.md)

---

## Dataset

The final analytical dataset contains approximately:

- **1,904 patient records**
- **500+ clinical and transcriptomic features**

The combined dataset includes:

- clinical characteristics
- tumor characteristics
- treatment information
- mutation information
- gene-expression features
- survival variables

The recurrence/metastasis classification target is an **engineered analytical proxy** rather than a prospectively observed clinical recurrence endpoint.

[View target definition](docs/target_definition.md)

---

## Analytical Approach

The project was developed across four analytical stages:

### 1. Clinical Data Consolidation

Clinical datasets were cleaned, standardized and consolidated into a patient level dataset.

### 2. Transcriptomic Data Consolidation

Mutation and gene-expression information was prepared and combined into patient level molecular features.

### 3. Multi-Omics Dataset Creation

Clinical and transcriptomic datasets were integrated using patient identifiers to create the final analytical dataset.

### 4. Predictive Modeling and Survival Analysis

The final workflow included:

- exploratory data analysis
- target and feature validation
- leakage control
- preprocessing pipelines
- feature selection
- model comparison
- hyperparameter tuning
- cross-validation
- final model selection
- calibration analysis
- subgroup validation
- Cox Proportional Hazards modeling

[View analytical methodology](docs/analytical_methodology.md)

---

## Leakage Control

Variables directly involved in constructing the recurrence/metastasis target were excluded from predictive modeling.

These included:

- tumor size
- positive lymph node count
- engineered high risk flag
- tumor stage score derived using tumor size

Survival and post outcome variables were also excluded from the classification feature set.

This was necessary to prevent the model from indirectly learning the rules used to construct the target.

---

## Model Development

Five classification approaches were evaluated:

1. Logistic Regression
2. Random Forest
3. Support Vector Machine
4. K-Nearest Neighbours
5. MLP Neural Network

The modeling framework included:

- stratified train-test splitting
- median numerical imputation
- most-frequent categorical imputation
- numerical standardisation
- categorical one-hot encoding
- constant-feature removal
- supervised feature selection using `SelectKBest`
- model-specific hyperparameter optimization
- stratified five-fold cross-validation

Hyperparameter tuning was performed using `RandomizedSearchCV`.

---

## Model Performance

The final model was selected automatically using cross-validation accuracy rather than manually selecting the strongest held-out test result.

### Selected Model: Random Forest

Approximate held-out performance:

| Metric | Result |
|---|---:|
| Test Accuracy | 69.3% |
| Balanced Accuracy | 68.1% |
| Precision | 64.2% |
| Recall | 60.6% |
| F1 Score | 62.4% |
| ROC-AUC | 75.0% |
| PR-AUC | 69.7% |

The selected model achieved moderate but meaningful predictive performance compared with the underlying class distribution.

The model should therefore be interpreted as a proof-of-concept rather than a clinically deployable prediction system.

---

## Probability Calibration

The selected model was also evaluated for probability calibration.

| Metric | Result |
|---|---:|
| Model Brier Score | 0.2011 |
| Baseline Brier Score | 0.2436 |

The lower Brier Score indicates that the model's predicted probabilities contained more information than assigning every patient the overall outcome prevalence.

---

## Subgroup Validation

Model performance was evaluated across:

- age groups
- tumor stages
- histologic grades

The analysis showed that overall performance was not consistent across all patient groups.

For example, some subgroups demonstrated reasonable overall accuracy but substantially weaker positive-class recall.

This highlights the importance of evaluating model behaviour beyond aggregate performance metrics.

---

## Survival Analysis

A multivariable Cox Proportional Hazards model was developed to evaluate patient characteristics associated with mortality over time.

Predictors were standardized to allow more meaningful comparison of effect strength.

### Significant Mortality-Associated Factors

| Factor | Standardized Hazard Ratio | Association |
|---|---:|---|
| Age at diagnosis | 1.516 | Higher mortality hazard |
| Positive lymph nodes | 1.273 | Higher mortality hazard |
| Tumor stage | 1.187 | Higher mortality hazard |
| Histologic grade | 1.139 | Higher mortality hazard |
| Tumor size | 1.113 | Higher mortality hazard |
| Therapy combinations | 0.908 | Lower mortality hazard |

Age at diagnosis showed the strongest adjusted association with mortality.

Mutation count was not statistically significant after adjustment for the clinical variables included in the model.

These results represent statistical associations and should not be interpreted as causal relationships.

---

## Key Findings

- Clinical and transcriptomic information contained measurable predictive signal for the engineered recurrence/metastasis target.
- Leakage-controlled models produced substantially more realistic performance than workflows containing target-derived variables.
- Random Forest achieved the strongest cross-validated performance among the evaluated models.
- The final model achieved approximately **69% test accuracy and 75% ROC-AUC**.
- Calibration performance improved over a prevalence-only probability baseline.
- Model performance varied across clinically relevant patient subgroups.
- Age at diagnosis was the strongest standardized mortality-associated factor in the Cox model.
- Lymph-node involvement, tumor stage, histologic grade and tumor size were also associated with increased mortality hazard.
- Mutation count did not show a significant independent association with mortality in the final multivariable analysis.

---

## Repository Structure

```text
multi-omics-breast-cancer-recurrence-metastasis-prediction/
│
├── data/
│   ├── raw/
│   ├── processed/
│   ├── data_dictionary.md
│   └── README.md
│
├── docs/
│   ├── analytical_methodology.md
│   ├── business_problem.md
│   ├── limitations_and_future_validation.md
│   ├── my_role_and_ownership.md
│   └── target_definition.md
│
├── notebooks/
│   ├── 01_clinical_data_consolidation.ipynb
│   ├── 02_transcriptomic_data_consolidation.ipynb
│   ├── 03_multi_omics_dataset_creation.ipynb
│   ├── 04_recurrence_metastasis_modeling.ipynb
│   └── README.md
│
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
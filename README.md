# Predictive Analysis of Breast Cancer Recurrence or Metastasis Using Multi-Omics Data

## Project Overview

This project develops an end-to-end multi omics analytics workflow to investigate breast cancer recurrence/metastasis risk and patient survival.

Clinical and transcriptomic datasets were consolidated at patient level, explored for clinically relevant patterns and prepared for machine learning analysis.

Five classification models were trained and tuned using leakage controlled preprocessing, supervised feature selection and stratified cross-validation. Survival analysis was additionally performed using Cox Proportional Hazards modeling to identify patient characteristics associated with mortality.

---

## Business Problem

Breast cancer outcomes are influenced by a combination of clinical characteristics and molecular information.

The objective of this project was to integrate these data sources and investigate whether they could be used to:

1. Classify patients into recurrence/metastasis risk groups
2. Compare different machine learning approaches
3. Identify clinical and molecular patterns associated with patient outcomes
4. Evaluate mortality associated factors using survival analysis.

[View detailed business problem](docs/business_problem.md)

---

## Data

The final multi omics dataset contains approximately **1,900 patient records** and more than **500 clinical and transcriptomic features**.

The analytical workflow combines:

- Patient clinical characteristics
- Treatment information
- Tumor characteristics
- Mutation information
- Transcriptomic gene-expression features
- Survival information.

The recurrence/metastasis outcome used for classification is an engineered analytical proxy rather than a prospectively observed clinical recurrence endpoint.

[View target definition](docs/target_definition.md)

---

## Analytical Workflow

The project was developed across four notebooks:

1. **Clinical Data Consolidation**  
   Clinical datasets were cleaned, standardized and consolidated at patient level.

2. **Transcriptomic Data Consolidation**  
   Gene-expression information was prepared and consolidated into patient level transcriptomic features.

3. **Multi-Omics Dataset Creation**  
   Clinical and transcriptomic datasets were integrated to create the final analytical dataset.

4. **Recurrence/Metastasis Modeling and Survival Analysis**  
   Exploratory analysis, dimensionality reduction, feature selection, machine learning, model validation, calibration, subgroup analysis and survival modeling were performed.

[View analytical methodology](docs/analytical_methodology.md)

---

## Machine Learning Approach

Five classification approaches were evaluated:

1. Logistic Regression
2. Random Forest
3. Support Vector Machine
4. K-Nearest Neighbors
5. MLP Neural Network

The modeling workflow included:

- leakage aware feature exclusion
- train-test separation
- stratified cross-validation
- preprocessing pipelines
- removal of constant features
- supervised feature selection
- hyperparameter optimization
- multi-metric model evaluation
- automatic final model selection based on cross-validation performance.

---

## Model Performance

The final model was selected automatically using cross-validation performance rather than manually choosing the model with the highest test-set score.

The selected **Random Forest** model achieved approximately:

- **70% held-out test accuracy**
- **75% ROC-AUC**
- improved probability calibration compared with the prevalence baseline.

The model demonstrated meaningful but moderate predictive signal and should therefore be interpreted as a proof-of-concept rather than a clinically deployable prediction system.

---

## Model Validation

Model validation extended beyond overall accuracy.

### Classification Performance

Performance was evaluated using:

- Accuracy
- Balanced Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- PR-AUC
- Confusion Matrix

### Calibration

The selected model achieved:

- **Model Brier Score: 0.2011**
- **Baseline Brier Score: 0.2436**

The lower model Brier Score indicates that predicted probabilities were more informative than simply assigning patients the overall outcome prevalence.

### Subgroup Validation

Performance was assessed across:

- Age groups
- Tumor stages
- Histologic grades

The analysis showed that aggregate model performance did not remain identical across patient subgroups, particularly for positive class recall.

---

## Survival Analysis

A multivariable Cox Proportional Hazards model was used to investigate factors associated with mortality.

Predictors were standardized to allow more meaningful comparison of effect strength across variables measured on different scales.

The strongest statistically significant mortality associated factors included:

| Factor | Standardized Hazard Ratio | Association |
|---|---:|---|
| Age at diagnosis | 1.516 | Higher mortality hazard |
| Positive lymph nodes | 1.273 | Higher mortality hazard |
| Tumor stage | 1.187 | Higher mortality hazard |
| Histologic grade | 1.139 | Higher mortality hazard |
| Tumor size | 1.113 | Higher mortality hazard |
| Therapy combinations | 0.908 | Lower mortality hazard |

Mutation count did not demonstrate a statistically significant independent association with mortality in the multivariable analysis.

---

## Key Findings

- Clinical and transcriptomic information contained measurable predictive signal for recurrence/metastasis risk.
- Leakage controlled model performance stabilized around 65–70% test accuracy across multiple algorithms.
- Random Forest provided the strongest cross-validated model performance in the final workflow.
- Probability calibration improved over the prevalence-only baseline.
- Model performance varied across clinically relevant patient subgroups.
- Age at diagnosis showed the strongest standardized association with mortality.
- Positive lymph node involvement, tumor stage, histologic grade and tumor size were also associated with increased mortality hazard.
- Mutation count was not independently associated with mortality in the final Cox model.

---

## Reproducibility

The workflow records:

- fixed random seeds
- train-test sample sizes
- final model parameters
- selected feature count
- model and dataset metadata
- Python and key package versions

This supports reproducibility and traceability of the analytical workflow.

---

## Limitations

The recurrence/metastasis classification target is an engineered proxy and not a prospectively observed clinical recurrence endpoint.

Validation was performed internally using train-test splitting and stratified cross-validation. Independent external validation would be required before conclusions about generalizability or clinical deployment.

Calibration and subgroup analysis provide additional internal validation, but they do not replace validation on an independent patient cohort.

Survival model findings represent statistical associations and should not be interpreted as causal effects.

[View limitations and future validation](docs/limitations_and_future_validation.md)

---

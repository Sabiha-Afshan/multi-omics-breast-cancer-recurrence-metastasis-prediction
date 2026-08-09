# Analytical Methodology

## 1. Data Preparation

Clinical records were consolidated into a patient level clinical dataset.

Mutation and gene-expression files were combined into a transcriptomic dataset.

The clinical and transcriptomic datasets were joined using `patient_id` to create the final multi omics analytical dataset.

## 2. Data Validation

The analytical workflow included:

- dataset shape and data type checks
- missing value analysis
- unique value inspection
- class distribution analysis
- outlier analysis
- separation of clinical and transcriptomic features
- validation of target and survival variables

## 3. Exploratory Data Analysis

Clinical, molecular and outcome patterns were explored using:

- summary statistics
- distribution analysis
- box plots
- correlation analysis
- heatmaps
- treatment group comparisons
- patient segmentation
- recurrence/metastasis analysis
- surviva related analysis

Principal Component Analysis was also explored to understand the dimensional structure of the high dimensional feature space.

## 4. Target Definition and Leakage Control

The recurrence/metastasis classification target was treated as an engineered analytical proxy rather than a prospectively observed clinical recurrence endpoint.

Variables directly used to construct the target, along with post outcome and survival related variables, were excluded from predictive modeling to reduce target leakage.

Patient identifiers were also excluded from model inputs.

## 5. Preprocessing and Feature Selection

A leakage controlled preprocessing pipeline was used so that all transformations were learned only from the training data.

The workflow included:

- median imputation for numerical variables
- most frequent imputation for categorical variables
- numerical standardisation
- one hot encoding of categorical variables
- removal of constant features
- supervised feature selection using `SelectKBest`

Preprocessing and feature selection were performed within the model pipeline and cross-validation process.

## 6. Model Development

5 classification approaches were evaluated:

1. Logistic Regression
2. Random Forest
3. Support Vector Machine
4. K-Nearest Neighbours
5. Multi-Layer Perceptron Neural Network

The dataset was divided into stratified training and held-out test sets.

Hyperparameter optimisation was performed using `RandomizedSearchCV` with stratified five fold cross-validation.

Model specific hyperparameters and feature selection settings were evaluated to identify configurations that generalised consistently across validation folds.

## 7. Model Evaluation and Selection

Models were evaluated using:

- training accuracy
- test accuracy
- balanced accuracy
- precision
- recall
- F1-score
- ROC-AUC
- PR-AUC
- training-test accuracy gap
- confusion matrix
- ROC curves

The final model was selected automatically using the highest cross-validation accuracy rather than manually selecting the model based on held-out test performance.

Additional metrics were retained to assess overfitting, discrimination and positive class performance.

## 8. Probability Calibration

The selected model was evaluated using probability calibration analysis.

Calibration performance was assessed using:

- calibration curves
- Brier Score
- comparison with a prevalence-based probability baseline

This provided an additional assessment of whether predicted probabilities corresponded reasonably with observed outcome frequencies.

## 9. Subgroup Performance Validation

Model performance was evaluated across clinically relevant patient subgroups, including:

- age groups
- tumor stages
- histologic grades

Accuracy, balanced accuracy, precision, recall and F1-score were calculated within each subgroup.

Subgroup sample size was considered when interpreting performance differences.

## 10. Survival Analysis

A multivariable Cox Proportional Hazards model was used to identify patient characteristics associated with mortality risk over time.

Death was explicitly defined as the survival event, while patients remaining alive were treated as censored observations.

The survival model included:

- age at diagnosis
- tumor stage
- tumor size
- positive lymph nodes
- histologic grade
- mutation count
- therapy combinations

Predictors were also standardised to allow more meaningful comparison of effect strength across variables measured on different scales.

Hazard ratios, confidence intervals and statistical significance were used to identify mortality associated factors.

## 11. Reproducibility

The workflow records key information required to reproduce the analysis, including:

- fixed random seed
- train-test sample sizes
- selected final model
- final hyperparameters
- selected feature count
- Python version
- major package versions

## 12. Responsible Interpretation

The project represents an analytical proof-of-concept.

The recurrence/metastasis classification target is an engineered proxy and the model has not undergone external clinical validation.

Results should therefore not be interpreted as a clinically validated diagnostic, prognostic or treatment-decision system.

Survival analysis findings represent statistical associations and should not be interpreted as causal effects.
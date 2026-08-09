# Notebooks

The notebooks follow the project workflow from source-data preparation through modelling and survival analysis.

## Notebook Sequence

### 01 — Clinical Data Consolidation

Extracts and combines patient level clinical records into a structured clinical dataset.

### 02 — Transcriptomic Data Consolidation

Prepares mutation and gene expression information for patient level analysis.

### 03 — Multi-Omics Dataset Creation

Integrates the clinical and transcriptomic datasets using the patient identifier and creates the final analytical dataset.

### 04 — Recurrence and Metastasis Modelling

Covers:

- exploratory data analysis
- missing value and outlier analysis
- clinical and gene level analysis
- feature engineering
- dimensionality reduction using PCA
- class imbalance handling using SMOTE
- hyperparameter tuning
- comparison of five classification models
- ROC-AUC and confusion matrix evaluation
- Cox Proportional Hazards survival analysis.

## Data Availability

The notebooks require separately authorised patient level datasets.

Source and processed datasets are not included in this repository.
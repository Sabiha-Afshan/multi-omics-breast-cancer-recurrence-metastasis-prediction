# Business Problem

Breast cancer outcomes are influenced by a combination of clinical characteristics, treatment history and molecular information.

Clinical records contain important information such as age at diagnosis, tumor stage, tumor size, lymph-node involvement, histologic grade, treatment history and survival outcomes. Transcriptomic data provides an additional molecular layer through patient level gene-expression patterns.

The objective of this project is to integrate clinical and transcriptomic information and develop an end-to-end analytical workflow for recurrence/metastasis risk modeling and survival analysis.

The analysis focuses on:

- consolidating patient-level clinical and transcriptomic data
- creating a unified multi-omics analytical dataset
- exploring important clinical, treatment and gene-level patterns
- controlling target leakage during predictive modeling
- handling high-dimensional transcriptomic features
- comparing multiple machine learning classification approaches
- tuning and selecting models using stratified cross-validation
- evaluating predictive performance using multiple classification metrics
- assessing model probability calibration
- validating model performance across clinically relevant patient subgroups
- identifying patient characteristics associated with mortality using Cox Proportional Hazards analysis

The recurrence/metastasis classification outcome is an engineered analytical proxy rather than a prospectively observed clinical recurrence endpoint.

The project is therefore intended as a data science and analytical proof-of-concept for investigating predictive and survival related patterns within the available multi-omics data. It does not represent a clinically validated diagnostic, prognostic or treatment decision system.
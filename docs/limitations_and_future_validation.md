# Limitations and Future Validation

This project demonstrates an end-to-end multi-omics modeling and survival-analysis workflow, but several limitations should be considered when interpreting the results.

## Current Limitations

- The recurrence/metastasis outcome used in the classification workflow is an engineered analytical proxy rather than a prospectively observed clinical recurrence endpoint.

- Model validation was performed using internal train-test splitting and stratified cross-validation. Independent external validation on a separate patient cohort would be required to assess generalizability.

- The selected model achieved moderate predictive performance and should therefore be treated as an analytical proof-of-concept rather than a clinically deployable prediction system.

- Subgroup validation showed that model performance varies across age groups, tumor stages and histologic grades, indicating that overall model performance does not remain consistent across all patient populations.

- Calibration analysis showed that the model's probability estimates were more informative than a prevalence-based probability baseline, although independent calibration assessment would still be required before any real-world use.

- The available dataset contains high-dimensional molecular information but a relatively limited patient sample size, which can increase the risk of model instability and limit generalizability.

- The survival analysis identified several clinical factors associated with mortality. These findings represent statistical associations and should not be interpreted as causal effects.

- Survival and classification analyses were performed using the available retrospective dataset and have not been evaluated prospectively in a clinical setting.

## Future Validation

Future development could include:

- External validation using an independent breast cancer patient cohort
- Temporal validation using patients collected during a different time period
- Validation using a prospectively observed recurrence/metastasis endpoint
- Integration of additional molecular and genomic predictors
- Model recalibration using independent validation data
- Prospective clinical evaluation
- Broader subgroup and fairness assessment
- Evaluation of model stability across different institutions and patient populations
- Model drift and performance monitoring if the system is later deployed
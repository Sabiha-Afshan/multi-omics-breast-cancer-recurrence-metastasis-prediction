# Target Definition

## Target Variable

The classification target used in this project is:

```text
recurrence/metastasis
```

The target is represented as:

0 = No recurrence/metastasis
1 = Recurrence/metastasis

## Target Construction

The recurrence/metastasis target was engineered during multi-omics dataset preparation using selected clinical risk criteria.

A patient was assigned to the positive class when either of the following conditions was met:

tumor size greater than 20 mm
one or more positive lymph nodes

An additional high-risk flag was also created during feature engineering, but this flag was derived from tumor size and lymph-node involvement and therefore did not provide an independent target criterion.

## Analytical Use

The target is used to train and compare binary classification models.

The models estimate the probability of a patient belonging to the engineered recurrence/metastasis risk class using the remaining available clinical and transcriptomic features.

Variables directly involved in constructing the target were excluded from predictive modeling to reduce target leakage.

These included:

tumor size
positive lymph-node count
engineered high-risk flag
tumor-stage score derived using tumor size

Survival and post outcome variables were also excluded from the classification feature set.

## Important Limitation

The target is an engineered analytical proxy rather than a prospectively observed or clinically confirmed recurrence/metastasis outcome.

The classification results therefore measure the ability of the models to identify patterns associated with the defined risk criteria rather than predict independently observed future recurrence or metastasis.

The model should be treated as an analytical proof-of-concept and should not be interpreted as a clinically validated diagnostic, prognostic or treatment-decision system.


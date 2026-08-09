# Data Access

The patient level clinical and transcriptomic datasets used in this project are not included in this repository.

The analytical dataset was created through three stages:

1. consolidation of clinical records
2. consolidation of mutation and gene-expression data
3. integration of both sources using `patient_id`.

The final dataset contains:

- clinical characteristics
- treatment information
- survival variables
- gene-expression features
- engineered analytical variables

Authorised users must obtain the source data separately and place it inside:

```text
data/raw/
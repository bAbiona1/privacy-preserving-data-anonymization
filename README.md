# Privacy-Preserving Data Anonymization

A Python-based study of how medical test records can be transformed to reduce re-identification risk while preserving useful statistical analyses.

## Approach

The notebook evaluates 414 test records from 100 patients. Direct identifiers are removed, ages and ZIP codes are generalized, and test dates are grouped into two-year periods. Disease and test-result labels are retained for analysis.

```mermaid
flowchart TD
 A[Input records] --> B[Identify sensitive fields and quasi-identifiers]
 B --> C[Suppress names and generalize age, region and date]
 C --> D[Compare statistical utility]
 C --> E[Evaluate re-identification risk]
 D --> F[Privacy-utility assessment]
 E --> F
```

## Results

The included notebook studies the version without persistent patient codes.

| Measure | Recorded result |
| --- | ---: |
| Test records retained | 414 |
| Equivalence classes | 36 |
| Minimum records per class (k) | 3 |
| Distinct l-diversity: Disease | 2 |
| Distinct l-diversity: Result | 2 |
| Maximum categorical distance: Disease | 0.754 |
| Maximum categorical distance: Result | 0.373 |

![Privacy evaluation](docs/assets/privacy-metrics.svg)

The broad demographic, disease-frequency and test-result comparisons are preserved. Removing patient links prevents patient-level disease-pair analysis, while generalized dates prevent exact intervals between tests from being recovered. The measured distribution distance also shows that grouping does not eliminate disclosure risk.

## Run the notebook

Open [the notebook](notebooks/anonymization-without-patient-codes.ipynb) in Google Colab and supply an authorized dataset with the expected columns. The original data and saved row-level outputs are not distributed.

## Author

Boluwatife Abiona

See [evaluation notes](docs/evaluation.md) for the scope of the recorded results.

# Selected EDA findings

The values below are descriptive findings from the submitted notebook and supplied data files.

- Current applications: 307,511 records and 122 original fields.
- Previous applications: 1,670,214 records and 37 original fields.
- The documented current-application screening reduced fields from 122 to 46 analytical fields.
- Target distribution: 91.93% `TARGET=0` and 8.07% `TARGET=1`, an approximately 11.39:1 ratio.
- Joining current applications to prior applications produced 1,413,701 matched history rows across 82 fields in the original workflow.
- The observed payment-difficulty rate for the Low-skill Laborers occupation segment was 17.15% in the supplied current-application data.
- Among matched rows where prior contract status was `Refused`, 88.00% had current `TARGET=0` and 12.00% had current `TARGET=1`.

## Interpretation cautions

These figures are data-specific descriptive statistics, not causal evidence, model performance or proof of a financial outcome. Segment sizes, feature definitions and class imbalance matter. Small occupation or income categories can have unstable rates. Do not use these findings alone to approve or reject applicants.

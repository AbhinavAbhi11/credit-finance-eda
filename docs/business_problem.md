# Business problem and objectives

## Context

A consumer-finance lender must balance two risks when reviewing an application:

- Declining an applicant who could repay may forgo a viable lending opportunity.
- Approving an applicant who later experiences payment difficulty may create a credit loss.

The case study uses exploratory data analysis to examine patterns in applicant attributes, loan attributes and earlier application outcomes.

## Target definition

The current-application dataset uses `TARGET` to distinguish customers with recorded payment difficulties (`1`) from the other cases (`0`). This distinction is specific to the supplied case-study data and should be confirmed against its data dictionary before reuse.

## Business objectives

1. Profile current applications and historical application decisions.
2. Assess missingness, data quality, unusual values and outliers.
3. Quantify target imbalance and perform class-aware analysis.
4. Explore categorical and numerical factors associated with payment difficulty.
5. Compare correlations separately for the two target groups.
6. Connect prior application outcomes to current repayment outcomes.
7. Present descriptive insights that can guide further risk analysis without treating EDA findings as lending rules.

## Decision-use caution

This project is an EDA case study, not a predictive credit model. Descriptive rates and correlations do not prove causation. They must not be used alone to approve, reject, price or otherwise treat individual applicants. Any production decision system would need independent validation, fairness review, explainability, privacy controls and regulatory assessment.

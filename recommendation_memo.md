# Customer Segmentation & Recommendation Memo

## Segment definitions and actions
| Segment | Rule | Suggested action |
|---|---|---|
| New customers | Tenure <= 12 months | Onboarding check-ins and early-life support |
| High-charge month-to-month | Month-to-month and monthly charges >= $90 | Value review and tailored retention support |
| Month-to-month customers | Month-to-month, excluding high-charge group | Explain annual-plan benefits; offer a voluntary plan review |
| Established customers | Tenure >= 36 months and not assigned earlier | Loyalty recognition and renewal check-ins |
| Developing customers | All remaining customers | Monitor service experience and provide relevant education |

## Explainable risk score (heuristic, not a probability)
- Tenure <= 12 months: +30
- Tenure 13-24 months: +15
- Month-to-month contract: +30
- Monthly charges >= $90: +20
- Monthly charges $70-$89.99: +10
- Electronic check payment: +10
- Cap at 100. Low 0-29; Medium 30-59; High 60-100.

## Validation and edge cases
Check missing/invalid tenure and charge values, negative values, duplicate customer IDs, and unknown contract/payment categories. Unknown categories receive no points for that rule and should be flagged for review. Compare observed churn rates by score band on a holdout dataset before operational use. Weights are assumptions and require business review. Use the score to prioritize human-reviewed retention support, not as an automatic eligibility or pricing decision.

## Data limitation
The bundled dataset is synthetic practice data, not the official course dataset. All counts and rates are illustrative. Replace it with the supplied course CSV and rerun the notebook before final submission.

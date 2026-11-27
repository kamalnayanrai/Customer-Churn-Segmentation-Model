# Customer Segmentation and Recommendation Model

## Files
- `customer_segmentation_analysis.ipynb`: reproducible analysis notebook.
- `data/customer_churn_sample.csv`: synthetic practice dataset.
- `outputs/customer_segments_and_risk_scores.csv`: customer-level segment, score and reasons.
- `outputs/segment_summary.csv`: segment summary table.
- `outputs/risk_band_validation.csv`: observed churn by score band.
- `outputs/recommendation_memo.md`: segment actions, score rules, limitations.

## Run
Open the notebook in Jupyter or Google Colab and run cells from top to bottom from this project folder.

## Score
Tenure <=12 months +30; tenure 13-24 +15; month-to-month +30; monthly charges >=$90 +20; charges $70-$89.99 +10; electronic check +10. Score capped at 100. Low 0-29, Medium 30-59, High 60-100. This is a heuristic prioritization index, not a probability.

## Important
Bundled data is synthetic practice data, not the official course CSV. Replace it with the supplied dataset and rerun before final submission if the assignment requires it.

# Automated Analytics Case Study — Analytics Case Study

## Executive Summary
This is a practice dataset that appears synthetic (5 of 6 categorical dimensions have nearly uniform segment shares (<2% deviation from equal split).), so findings are not real business evidence. The analysis evaluates a clean dataset of 50,000 records derived from an initial raw volume of 55,500 rows within the healthcare and hospital administration domain. Total billing tracked across the dataset amounts to 1,277,784,576.67 USD, with an average billing amount of 25,555.69 USD per record. 

## Methodology & Checks Performed
The dataset underwent a structured data pipeline to ensure integrity before analytical aggregation. The following checks were executed:
- Exact row deduplication across all raw columns
- Fuzzy near-duplicate detection across all columns except Age (first record kept; true age unknown)
- Negative Billing Amount audit and exception flagging
- Date parsing and boundary-month completeness check
- Text hygiene cleanup on person and organization names (preserving *_Original audit columns)

## Financial & Operational Findings
- **Total Billing Amount:** 1,277,784,576.67 USD
- **Average Billing Amount:** 25,555.69 USD
- **Exception Metrics:** A total of 96 negative records were identified, totaling -47,650.40 USD.
- **Segment Distributions:** Categorical and demographic dimensions—including Blood Type, Medical Condition, Insurance Provider, Medication, Test Results, and Age Group—exhibit highly uniform distributions across their respective segments, reflecting the synthetic nature of the underlying data source.

## Data Quality & Limitations
- **Raw vs. Clean Volume:** 55,500 raw rows were ingested, yielding 50,000 total clean rows after processing.
- **Deduplication Adjustments:** Exactly 534 exact duplicates were removed. Additionally, 4,966 near-duplicate pairs were removed where the first record was kept and true age is unknown (leaving 4,966 surviving age-conflict rows).
- **Temporal Boundaries:** The dataset contains partial boundary months at the start and end of the timeline: 2019-05 (partial start month: 615 records vs ~833 full-month median) and 2024-05 (partial end month: 190 records vs ~833 full-month median).
- **Synthetic Nature:** Due to the uniform segment shares across 5 of 6 categorical dimensions, the dataset lacks organic variance, precluding real-world business diagnosis or predictive modeling.

## Recommendations
- Do not utilize these findings for operational planning, revenue forecasting, or clinical decision-making due to the synthetic origin of the data.
- Implement upstream data collection controls to prevent the generation of negative billing amounts and duplicate transaction entries.
- Standardize data ingestion pipelines to capture complete calendar months, avoiding partial-month distortions at timeline boundaries.

---
## Visual Analytics Dashboard
### Overview: Monthly Billing Amount Trend (Straight Line, * = Partial Month)
![Overview: Monthly Billing Amount Trend (Straight Line, * = Partial Month)](charts/01_overview_1_monthly_billing_amount_trend_straight_line_pa.png)

### Overview: Monthly Record Volume (* = Partial Month)
![Overview: Monthly Record Volume (* = Partial Month)](charts/01_overview_2_monthly_record_volume_partial_month.png)

### Value Breakdown: Total Billing Amount by Blood Type (USD)
![Value Breakdown: Total Billing Amount by Blood Type (USD)](charts/02_value_breakdown_1_total_billing_amount_by_blood_type_usd.png)

### Value Breakdown: Total Billing Amount by Medical Condition (USD)
![Value Breakdown: Total Billing Amount by Medical Condition (USD)](charts/02_value_breakdown_2_total_billing_amount_by_medical_condition_usd.png)

### Value Breakdown: Total Billing Amount by Insurance Provider (USD)
![Value Breakdown: Total Billing Amount by Insurance Provider (USD)](charts/02_value_breakdown_3_total_billing_amount_by_insurance_provider_us.png)

### Operations: Average Avg Metric by Blood Type
![Operations: Average Avg Metric by Blood Type](charts/03_operations_1_average_avg_metric_by_blood_type.png)

### Operations: Average Avg Metric by Insurance Provider
![Operations: Average Avg Metric by Insurance Provider](charts/03_operations_2_average_avg_metric_by_insurance_provider.png)

### Operations: Average Billing Amount by Medication (USD)
![Operations: Average Billing Amount by Medication (USD)](charts/03_operations_3_average_billing_amount_by_medication_usd.png)

### Data Quality: Audit Exceptions & Data Quality Flags by Category
![Data Quality: Audit Exceptions & Data Quality Flags by Category](charts/04_data_quality_1_audit_exceptions_data_quality_flags_by_catego.png)
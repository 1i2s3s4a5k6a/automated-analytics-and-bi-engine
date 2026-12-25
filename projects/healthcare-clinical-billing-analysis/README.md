# Automated Analytics Case Study — Analytics Case Study

## Executive Summary
This is a practice dataset that appears synthetic (5 of 6 categorical dimensions have nearly uniform segment shares (<2% deviation from equal split).), so findings are not real business evidence. The analysis evaluates 50,000 deduplicated records spanning healthcare clinical billing operations. Key financial figures include a total Billing Amount of 1,277,784,576.67 USD and an average Billing Amount of 25,555.69 USD per record. Data governance processing removed 534 exact duplicates and 4,966 near-duplicate pairs, while auditing 96 negative records totaling -47,650.40 USD.

## Methodology & Checks Performed
The dataset underwent rigorous validation and cleaning pipelines prior to aggregation. The following checks were executed:
- Exact row deduplication across all raw columns
- Fuzzy near-duplicate detection across all columns except Age (first record kept; true age unknown)
- Negative Billing Amount audit and exception flagging
- Date parsing and boundary-month completeness check
- Text hygiene cleanup on person and organization names (preserving *_Original audit columns)

The raw dataset comprised 55,500 rows, which was reduced to 50,000 clean records after removing 534 exact duplicates and 4,966 near-duplicate age pairs. 

## Financial & Operational Findings
- **Total Billing Amount:** 1,277,784,576.67 USD
- **Average Billing Amount:** 25,555.69 USD
- **Negative Billing Exceptions:** 96 records, totaling -47,650.40 USD
- **Segment Distributions:**
  - *Blood Type:* 8 segments ranging from 12.40% (O-, 6,200 records, 160,481,078.79 USD) to 12.58% share (AB+, 6,291 records, 159,668,635.19 USD).
  - *Medical Condition:* 6 segments ranging from 16.54% (Asthma, 8,272 records, 212,434,982.27 USD) to 16.88% share (Arthritis, 8,439 records, 215,078,081.23 USD).
  - *Insurance Provider:* 5 segments ranging from 19.70% (Aetna, 9,848 records, 251,691,000.22 USD) to 20.18% share (Cigna, 10,091 records, 257,630,677.54 USD).
  - *Medication:* 5 segments ranging from 19.96% (Paracetamol, 9,978 records, 255,263,202.98 USD) to 20.06% share (Lipitor, 10,032 records, 254,125,457.31 USD).
  - *Test Results:* 3 segments ranging from 33.09% (Inconclusive, 16,544 records, 424,929,436.20 USD) to 33.54% share (Abnormal, 16,772 records, 428,062,694.27 USD).
  - *Age Group:* 5 segments ranging from 16.28% (75+, 8,141 records, 207,840,083.83 USD) to 22.34% share (45-59, 11,172 records, 285,470,145.92 USD).

## Data Quality & Limitations
- **Synthetic Characteristics:** As noted, 5 of the 6 categorical dimensions exhibit nearly uniform segment shares with less than 2% deviation from an equal split, indicating synthetic generation rather than organic clinical distribution.
- **Partial Boundary Months:** Record counts drop at the dataset boundaries due to incomplete months:
  - `2019-05` (partial start month: 615 records vs. ~833 full-month median)
  - `2024-05` (partial end month: 190 records vs. ~833 full-month median)
- **Deduplication Artifacts:** The removal of 4,966 near-duplicate pairs retained the first record while the true age remained unknown, introducing potential survivor bias in age-related subsets.
- **Negative Billing Values:** 96 negative transactions (-47,650.40 USD total) indicate potential credit memos, refunds, or data entry errors requiring downstream handling.

## Recommendations
1. **Exclude from Production Decisions:** Given the synthetic nature of the practice dataset, do not use these figures for clinical capacity planning, revenue forecasting, or operational budgeting.
2. **Standardize Boundary Date Filters:** Exclude partial start and end months (`2019-05` and `2024-05`) from any longitudinal or time-series trend analysis to prevent skewing metrics.
3. **Implement Pre-Ingestion Anomaly Gates:** Build automated rules to intercept and flag negative billing amounts (-47,650.40 USD total across 96 records) prior to data loading.
4. **Refine Deduplication Protocols:** For future pipelines involving near-duplicates (such as the 4,966 pairs identified), establish deterministic tie-breaking logic rather than defaulting to the first observed record.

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
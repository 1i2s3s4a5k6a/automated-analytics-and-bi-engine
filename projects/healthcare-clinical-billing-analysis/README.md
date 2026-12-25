# Healthcare Clinical & Billing Operations — Analytics Case Study

## Executive Summary
This report presents an analytical review of healthcare clinical and billing operations based on a practice dataset that appears synthetic, so findings are not real business evidence. Following rigorous data cleaning and validation, the final dataset comprises 50,000 deduplicated records reflecting a total billing volume of 1,277,784,576.67 USD. Across all analyzed patient encounters, the average bill stands at 25,555.69 USD, and the average length of stay is 15.5 days (with a minimum stay of 1 day). 

## Methodology & Checks Performed
Data governance and integrity protocols were applied to ensure analytical reliability. Specifically, the following checks were executed:
- Exact row deduplication across all raw columns
- Fuzzy near-duplicate detection across all columns except Age (1-5 year discrepancy)
- Negative billing amount audit and exception flagging
- Date parsing, Length of Stay derivation (Discharge - Admission), and boundary-month completeness check
- Title Case name cleanup and stray comma / trailing "and" cleanup on hospital names (preserving *_Original columns)

Through these procedures, 534 exact duplicates and 4,966 near-duplicate pairs differing only in Age were identified and addressed, leaving 50,000 clean rows for evaluation.

## Financial & Operational Findings
Analysis of the 50,000 clean records reveals consistent financial and operational distributions across segments:
- **Financial Totals:** Total cumulative billing reached 1,277,784,576.67 USD, maintaining a remarkably stable average bill of 25,555.69 USD across categories. An exception audit surfaced 96 negative bills totaling -47,650.4 USD.
- **Length of Stay:** The overall average length of stay is 15.5 days, with a minimum duration of 1 day recorded for short-stay encounters.
- **Gender Breakdown:** Male patients accounted to 24,989 records (49.98%) with 640,463,621.98 USD in total billing (avg. 25,629.82 USD), while Female patients represented 25,011 records (50.02%) with 637,320,954.69 USD in total billing (avg. 25,481.63 USD).
- **Blood Type Segments:** Patient distribution across blood types remains evenly balanced near 12.4% to 12.58% per category (ranging from 6,200 records for O- to 6,291 records for AB+), with average bills tightly clustered around 25,255 USD to 25,884 USD.
- **Medical Conditions:** Cases are evenly distributed across Diabetes (8,384 records; 215,087,595.45 USD), Arthritis (8,439 records; 215,078,081.23 USD), Obesity (8,292 records; 213,800,949.67 USD), Asthma (8,272 records; 212,434,982.27 USD), Hypertension (8,319 records; 212,086,399.11 USD), and Cancer (8,294 records; 209,296,568.94 USD).
- **Insurance Providers:** Volume spans evenly across Medicare (10,058 records; 257,744,258.20 USD), Cigna (10,091 records; 257,630,677.54 USD), Blue Cross (10,001 records; 256,536,291.55 USD), UnitedHealthcare (10,002 records; 254,182,349.16 USD), and Aetna (9,848 records; 251,691,000.22 USD).
- **Admission Types:** Encounters split evenly between Elective (16,827 records; 431,087,137.98 USD), Urgent (16,784 records; 428,311,378.82 USD), and Emergency (16,389 records; 418,386,059.87 USD).
- **Age Demographics:** Patient volume spans across age brackets 45-59 (11,172 records; 285,470,145.92 USD), 30-44 (11,044 records; 283,004,021.97 USD), 60-74 (10,941 records; 279,722,596.27 USD), 18-29 (8,702 records; 221,747,728.68 USD), and 75+ (8,141 records; 207,840,083.83 USD).

## Data Quality & Limitations
Several structural anomalies and limitations should be noted:
1. **Synthetic Data Characteristics:** The uniform distribution across demographics, medical conditions, insurers, and admission types—paired with nearly identical average billing amounts (~25,555.69 USD)—strongly indicates that the dataset is synthetic.
2. **Age Discrepancies:** A total of 4,966 near-duplicate record pairs were identified where rows matched identically except for a 1-to-5-year discrepancy in the Age field. Both variants were retained as surviving age conflict rows during processing.
3. **Temporal Boundary Gaps:** The dataset exhibits partial start and end months. Specifically, May 2019 contains only 615 records (compared to a full-month median of ~833 records), and May 2024 contains only 190 records.
4. **Billing Anomalies:** The presence of 96 negative billing records totaling -47,650.4 USD highlights data entry or ledger inversion errors within the billing pipeline.

## Recommendations
- **Adopt Realistic Simulation Models:** Future practice datasets should incorporate skewed real-world demographic distributions, correlated clinical variables, and realistic billing variance to better mimic production environments.
- **Implement Upstream Age Validation:** Establish strict validation rules at the data entry layer to prevent conflicting age entries for recurring patient profiles.
- **Investigate Negative Billing Entries:** Conduct a comprehensive audit of the 96 negative billing records (-47,650.4 USD total) to determine whether they represent refunds, billing adjustments, or systematic ledger errors.
- **Standardize Temporal Windows:** Exclude partial boundary months (May 2019 and May 2024) from time-series trend analysis to prevent distortion in monthly throughput and financial reporting.

---
## Visual Analytics Dashboard
### Dashboard: Monthly Total Billing Trend Straight Line Par
![Dashboard: Monthly Total Billing Trend Straight Line Par](charts/01_overview_1_monthly_total_billing_trend_straight_line_par.png)

### Dashboard: Monthly Admissions Volume Partial Month
![Dashboard: Monthly Admissions Volume Partial Month](charts/01_overview_2_monthly_admissions_volume_partial_month.png)

### Dashboard: Total Billing By Insurance Provider Usd
![Dashboard: Total Billing By Insurance Provider Usd](charts/02_billing_1_total_billing_by_insurance_provider_usd.png)

### Dashboard: Total Billing By Medical Condition Usd
![Dashboard: Total Billing By Medical Condition Usd](charts/02_billing_2_total_billing_by_medical_condition_usd.png)

### Dashboard: Total Billing By Admission Type Usd
![Dashboard: Total Billing By Admission Type Usd](charts/02_billing_3_total_billing_by_admission_type_usd.png)

### Dashboard: Average Length Of Stay By Medical Condition
![Dashboard: Average Length Of Stay By Medical Condition](charts/03_operations_1_average_length_of_stay_by_medical_condition.png)

### Dashboard: Average Length Of Stay By Admission Type
![Dashboard: Average Length Of Stay By Admission Type](charts/03_operations_2_average_length_of_stay_by_admission_type.png)

### Dashboard: Of 
![Dashboard: Of ](charts/03_operations_3_average_bill_by_patient_age_group_usd_100_of_.png)

### Dashboard: Audit Exceptions Data Quality Flags By Catego
![Dashboard: Audit Exceptions Data Quality Flags By Catego](charts/04_data_quality_1_audit_exceptions_data_quality_flags_by_catego.png)
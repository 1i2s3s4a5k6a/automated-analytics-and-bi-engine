# Healthcare Clinical & Billing Operations — Analytics Case Study

## Executive Summary
This analytics case study evaluates clinical and billing operations using a practice dataset that appears synthetic, meaning findings do not represent real-world business evidence. The analysis is based on 50,000 deduplicated records reflecting a total billing volume of 1,277,784,576.67 USD. Across the dataset, the average bill stands at 25,555.69 USD, and the average length of stay is 15.5 days. Because the data characteristics—such as uniform demographic distributions and highly consistent average billing amounts across clinical and insurance categories—strongly suggest synthetic generation, these metrics should be interpreted as a technical exploration of the dataset structure rather than empirical clinical observations.

## Methodology & Checks Performed
The evaluation applied a rigorous sequence of data validation and cleaning protocols to prepare the records for analysis. The checks executed include:
* Exact row deduplication across all raw columns
* Fuzzy near-duplicate detection across all columns except Age (1–5 year discrepancy)
* Negative billing amount audit and exception flagging
* Date parsing, Length of Stay derivation (Discharge - Admission), and boundary-month completeness check
* Title Case name cleanup and stray comma / trailing "and" cleanup on hospital names (preserving *_Original columns)

Through these steps, 534 exact duplicates were removed from the initial 55,500 raw rows. Additionally, 4,966 near-duplicate pairs differing only in Age were identified; the first record of each pair was kept, though the true age remains unknown. This left exactly 50,000 clean rows for operational and financial aggregation.

## Financial & Operational Findings
The cleaned dataset encompasses 1,277,784,576.67 USD in total billing across 50,000 stays. Key operational and financial markers include:
* **Billing Overview:** The overall average bill is 25,555.69 USD. A total of 96 negative bills were identified, summing to -47,650.40 USD.
* **Length of Stay:** The average length of stay is 15.5 days, with a minimum length of stay of 1 day. 
* **Demographics & Gender:** Distribution between Male (24,989 records, 49.98% share, 640,463,621.98 USD total billing) and Female (25,011 records, 50.02% share, 637,320,954.69 USD total billing) is virtually balanced, with average bills of 25,629.82 USD and 25,481.63 USD respectively.
* **Blood Types:** Across the eight blood type categories, record shares range tightly between 12.40% (O-) and 12.58% (AB+), with average bills moving within a narrow band from 25,255.60 USD (O+) to 25,884.04 USD (O-).
* **Medical Conditions:** Conditions are evenly distributed among Diabetes (8,384 records), Arthritis (8,439 records), Obesity (8,292 records), Asthma (8,272 records), Hypertension (8,319 records), and Cancer (8,294 records), each maintaining average bills near the 25,500 USD baseline.
* **Insurance Providers:** Payer volume is evenly split across Medicare (10,058 records), Cigna (10,091 records), Blue Cross (10,000 records), UnitedHealthcare (10,002 records), and Aetna (9,848 records). Average bills by provider hover uniformly between 25,413.15 USD and 25,651.06 USD.
* **Admission Types:** Stays are categorized across Elective (16,827 records), Urgent (16,784 records), and Emergency (16,389 records), maintaining consistent average billing amounts of 25,618.78 USD, 25,519.03 USD, and 25,528.47 USD respectively.
* **Age Groups:** Volume peaks in the 45–59 bracket (11,172 records) and 30–44 bracket (11,044 records), followed by 60–74 (10,941 records), 18–29 (8,702 records), and 75+ (8,141 records). Average bills remain uniform across all age cohorts.

## Data Quality & Limitations
Several structural anomalies and data quality limitations constrain analytical depth:
* **Synthetic Data Artifacts:** The near-uniform distribution of records, identical mean billing amounts (~25,555.69 USD) across every distinct segment (gender, blood type, condition, insurer, and admission type), and lack of variance point directly to a synthetic data generation process.
* **Near-Duplicate Age Conflict:** The existence of 4,966 near-duplicate pairs differing only in Age indicates underlying record linkage challenges. Retaining the first record while discarding the second introduces unmitigated uncertainty regarding the true age profile of those cohorts.
* **Boundary Month Completeness:** Examination of admission timelines exposed partial boundary months. May 2019 contains only 615 records, and May 2024 contains only 190 records, both falling well below the full-month median of approximately 833 records. This limits month-over-month trend analysis for those periods.
* **Negative Billing Exceptions:** The presence of 96 negative bills totaling -47,650.40 USD requires root-cause auditing in a production environment, as negative values distort aggregate revenue calculations if left unaddressed.

## Recommendations
1. **Establish Synthetic Data Guardrails:** Acknowledge that because the underlying data is synthetic, analytical insights derived here must not be used to drive clinical staffing, pricing models, or operational budgeting. 
2. **Investigate Negative Billing Anomalies:** Audit the transaction workflows and billing systems that generated the 96 negative bills to determine whether they represent refunds, adjustments, or data entry errors.
3. **Refine Deduplication Protocols:** Implement stricter multi-attribute matching rules to handle age discrepancies and near-duplicates natively, minimizing reliance on arbitrary record dropping.
4. **Enforce Temporal Completeness Checks:** Filter out partial boundary months (such as May 2019 and May 2024) during time-series reporting to prevent seasonal or longitudinal distortion.

---
## Visual Analytics Dashboard
### Overview: Monthly Total Billing Trend (Straight Line, * = Partial Month)
![Overview: Monthly Total Billing Trend (Straight Line, * = Partial Month)](charts/01_overview_1_monthly_total_billing_trend_straight_line_par.png)

### Overview: Monthly Admissions Volume (* = Partial Month)
![Overview: Monthly Admissions Volume (* = Partial Month)](charts/01_overview_2_monthly_admissions_volume_partial_month.png)

### Billing: Total Billing by Insurance Provider (USD)
![Billing: Total Billing by Insurance Provider (USD)](charts/02_billing_1_total_billing_by_insurance_provider_usd.png)

### Billing: Total Billing by Medical Condition (USD)
![Billing: Total Billing by Medical Condition (USD)](charts/02_billing_2_total_billing_by_medical_condition_usd.png)

### Billing: Total Billing by Admission Type (USD)
![Billing: Total Billing by Admission Type (USD)](charts/02_billing_3_total_billing_by_admission_type_usd.png)

### Operations: Average Length of Stay by Medical Condition
![Operations: Average Length of Stay by Medical Condition](charts/03_operations_1_average_length_of_stay_by_medical_condition.png)

### Operations: Average Length of Stay by Admission Type
![Operations: Average Length of Stay by Admission Type](charts/03_operations_2_average_length_of_stay_by_admission_type.png)

### Operations: Average Bill by Patient Age Group (USD, 100% of Records)
![Operations: Average Bill by Patient Age Group (USD, 100% of Records)](charts/03_operations_3_average_bill_by_patient_age_group_usd_100_of_.png)

### Data Quality: Audit Exceptions & Data Quality Flags by Category
![Data Quality: Audit Exceptions & Data Quality Flags by Category](charts/04_data_quality_1_audit_exceptions_data_quality_flags_by_catego.png)
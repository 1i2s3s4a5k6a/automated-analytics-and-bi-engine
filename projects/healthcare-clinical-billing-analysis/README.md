# Healthcare Clinical & Billing Operations — Executive Analytics Case Study

## 1. Executive Summary (Main Finding, Evidence & Immediate Action)

* **Main Finding:** Hospital operational volume and financial yield are distributed with near-perfect uniformity across all categorical dimensions, indicating a synthetically balanced dataset rather than natural clinical variance. Across 54,966 operational events, gross billing totals $1,404,068,339.23 with a mean of $25,544.31 per transaction.
* **Evidence:** Categorical splits for Insurance Providers (Cigna at 20.27% down to Aetna at 19.69%), Medical Conditions (Arthritis at 16.77% down to Asthma at 16.55%), and Admission Types (Elective at 33.61% down to Emergency at 32.93%) show virtually zero variance. Furthermore, temporal data contains incomplete boundary months (e.g., 2024-05 with 212 rows and 2024-06 with 22 rows versus an approximate 911 monthly average). 
* **Immediate Action:** Audit downstream reporting pipelines to verify whether the source data represents a randomized test environment or a production system. Suspend automated executive billing decisions tied to this extract until data lineage and collection integrity are confirmed.

## 2. Scope, Entity Grain & Measure Definitions

* **Target Audience:** Executive Leadership & Operations Management.
* **Entity Grain:** Exactly one row represents one individual operational event / transaction record (inferred from schema), spanning 54,966 total clean rows across 15 columns.
* **Measure Definitions:**
  * **Age:** Arithmetic mean of Age across 54,966 valid records. The metric is expressed as an average (mean of 51.54 years, median of 52, standard deviation of 19.61) and is not summed.
  * **Billing Amount:** Gross sum of Billing Amount across 54,966 records, totaling $1,404,068,339.23. This figure explicitly includes 106 negative credit and refund adjustment rows (minimum value of -$2,008.49, maximum value of $52,764.28).

## 3. Core Financial & Operational Findings (Facts vs. Interpretations)

* **Fact:** The aggregate gross billing volume across the 61-month operational window stands at $1,404,068,339.23 from 54,966 valid events. 
* **Interpretation (Hypothesis):** The presence of 106 negative billing values suggests that financial reporting includes patient credits, refunds, or retroactive insurance adjustments. However, without transactional sub-ledger codes, it cannot be verified whether these negative amounts stem from billing errors or formal credit memos.
* **Fact:** Patient demographics and clinical classifications show absolute parity. Gender splits are precisely balanced (Male: 50.02%, Female: 49.98%), and Blood Types divide evenly into eight buckets (~12.5% each).
* **Interpretation (Hypothesis):** The uniform distribution across medical conditions, medications, and insurance providers implies that the dataset was generated using uniform random sampling or synthetic data generation tools rather than organic patient intake patterns.

## 4. Segment Mix, Period Comparison & Anomaly Audit

* **Temporal Scope & Completeness:** The dataset records events between May 8, 2019, and June 6, 2024 (62 total months). 
* **Period Comparison:** Comparing the historical timeline into equal halves demonstrates absolute stability. The first-half mean age is 51.66 years compared to 51.41 years in the second half (-0.47% change). Average billing amounts similarly remained flat, moving from $25,611.31 in the first half to $25,477.30 in the second half (-0.52% change).
* **Anomaly Audit:** 
  * **Boundary Months:** Admission Date records an incomplete end month in 2024-05 (212 rows). Discharge Date records incomplete boundary months in 2019-05 (273 rows) and 2024-06 (22 rows). 
  * **Financial Outliers:** 106 negative values exist within the Billing Amount column. These values do not violate 3-standard-deviation thresholds (zero 3-SD outliers detected), but they require isolation during net revenue cycle analysis.

## 5. Strategic Recommendations (Benefit, Risk, Confidence & Falsifiability)

* **Recommendation 1: Implement Automated Data Lineage Audits for Ingested Datasets**
  * **Expected Benefit:** Prevents downstream executive reporting errors by automatically flagging synthetic uniformity and incomplete boundary months before data reaches dashboards.
  * **Risk:** Initial engineering overhead required to configure distribution-testing scripts within the ETL pipeline.
  * **Confidence Level:** High 
    * *Rationale:* The mathematical uniformity across categorical fields (e.g., all 8 blood types resting near 12.5%) provides definitive proof of non-organic data generation.
  * **What Would Change My Mind:** Provision of data dictionary documentation confirming that intake quotas were actively enforced to balance clinical trial cohorts.

* **Recommendation 2: Separate Gross Billing Reconciliations from Credit Adjustments**
  * **Expected Benefit:** Provides finance leadership with an accurate net revenue figure by isolating the 106 negative credit/refund rows ($2,008.49 max refund) from standard billing inflows.
  * **Risk:** Temporary disruption to historical financial trend dashboards while ledger classifications are updated.
  * **Confidence Level:** High 
    * *Rationale:* Conflating refunds with gross charges artificially depresses true billing yield calculations.
  * **What Would Change My Mind:** Confirmation from accounting that negative billing rows represent system error logs rather than financial adjustments.

* **Recommendation 3: Restrict Operational Capacity Planning Until Production Data is Verified**
  * **Expected Benefit:** Avoids misallocation of staffing and clinical resources based on artificially balanced patient admission types (Elective 33.61%, Urgent 33.46%, Emergency 32.93%).
  * **Risk:** Delay in localized department budgeting cycles while data sources are re-evaluated.
  * **Confidence Level:** Medium 
    * *Rationale:* While the distribution is mathematically suspicious, operational workflows may genuinely reflect strict scheduling caps.
  * **What Would Change My Mind:** Corroborating physical hospital logs that match the exact timestamp and volume distribution of the digital extract.

## 6. Data Limitations, Unresolved Issues & What This Data Cannot Show

* **Dataset Boundaries:** The dataset covers 54,966 records from May 2019 to June 2024, but suffers from severe boundary truncation in May 2024 (Admissions) and June 2019/2024 (Discharges). Trend analyses spanning these partial months will yield distorted monthly run rates.
* **Synthetic Distribution Constraints:** The uniform spread across medical conditions, insurance providers, and medications indicates that standard clinical concentrations (such as seasonal flu spikes or regional disease prevalences) are absent. 
* **Unresolved Financial Variables:** The 106 negative billing entries lack categorical tags explaining whether they represent insurance clawbacks, patient refunds, or write-offs.
* **What This Data Cannot Prove:** This dataset cannot prove clinical efficacy, physician performance, patient readmission rates, or true operational profitability, as it lacks cost-accounting metrics, longitudinal patient tracking identifiers, and severity-of-illness scoring.

---
## Visual Analytics Dashboard
### Executive Date & Gender: Monthly Total Billing Amount Trend (Date of Admission)
![Executive Date & Gender: Monthly Total Billing Amount Trend (Date of Admission)](charts/01_executive_date_gender_1_monthly_total_billing_amount_trend_date_of_ad.png)

### Executive Date & Gender: Total Billing Amount Share by Gender
![Executive Date & Gender: Total Billing Amount Share by Gender](charts/01_executive_date_gender_2_total_billing_amount_share_by_gender.png)

### Executive Date & Gender: Total Billing Amount by Blood Type
![Executive Date & Gender: Total Billing Amount by Blood Type](charts/01_executive_date_gender_3_total_billing_amount_by_blood_type.png)

### Executive Date & Gender: Monthly Record Volume (Date of Admission)
![Executive Date & Gender: Monthly Record Volume (Date of Admission)](charts/01_executive_date_gender_4_monthly_record_volume_date_of_admission.png)

### Medical & Admission Analysis: Avg Age Across Medical Condition
![Medical & Admission Analysis: Avg Age Across Medical Condition](charts/02_medical_admission_analysis_1_avg_age_across_medical_condition.png)

### Medical & Admission Analysis: Total Billing Amount by Admission Type
![Medical & Admission Analysis: Total Billing Amount by Admission Type](charts/02_medical_admission_analysis_2_total_billing_amount_by_admission_type.png)

### Medical & Admission Analysis: Total Billing Amount Share by Insurance Provider
![Medical & Admission Analysis: Total Billing Amount Share by Insurance Provider](charts/02_medical_admission_analysis_3_total_billing_amount_share_by_insurance_provi.png)

### Medical & Admission Analysis: Billing Amount vs. Age
![Medical & Admission Analysis: Billing Amount vs. Age](charts/02_medical_admission_analysis_4_billing_amount_vs_age.png)

### Discharge & Medication Break: Monthly Record Volume (Discharge Date)
![Discharge & Medication Break: Monthly Record Volume (Discharge Date)](charts/03_discharge_medication_break_1_monthly_record_volume_discharge_date.png)

### Discharge & Medication Break: Avg Age Across Medication
![Discharge & Medication Break: Avg Age Across Medication](charts/03_discharge_medication_break_2_avg_age_across_medication.png)

### Discharge & Medication Break: Total Billing Amount Share by Test Results
![Discharge & Medication Break: Total Billing Amount Share by Test Results](charts/03_discharge_medication_break_3_total_billing_amount_share_by_test_results.png)
# Healthcare Clinical & Billing Operations — Executive Analytics Case Study

## 1. Executive Summary (Main Finding, Evidence & Immediate Action)

* **Main Finding:** Patient volume, billing generation, and clinical resource utilization are distributed with near-perfect uniformity across all primary operational categories, defying typical real-world healthcare variance and signaling synthetic or highly standardized administrative distribution.
* **Evidence:** Across 54,966 cleaned patient records spanning May 2019 to June 2024, gross billing totaled $1,404,068,339.23 with a mean billing amount of $25,544.31. Categorical breakdowns across Insurance Provider (Cigna at 20.27% down to Aetna at 19.69%), Medical Condition (Arthritis at 16.77% down to Asthma at 16.55%), Blood Type (ranging between 12.38% and 12.55%), and Admission Type (Elective at 33.61%, Urgent at 33.46%, Emergency at 32.93%) exhibit an absence of natural skew or operational bottlenecks. 
* **Immediate Action:** Operations management must audit the ingestion pipelines and electronic health record (EHR) data extraction scripts to verify whether artificial data generation, preprocessing rounding, or imputation generated this uniform distribution before utilizing these metrics for financial forecasting or clinical staffing allocation.

---

## 2. Deliverable Scope, Entity Grain & Measure Definitions

* **Deliverable & Scope Confirmation:** Google Sheets Multi-Dashboard + Markdown Executive Report + GitHub Case Study.
* **Target Deadline:** Fri Dec 25 2026 00:00:00 GMT+0000 (Greenwich Mean Time).
* **Decision Supported:** Analyze patient billing drivers, admission trends, and clinical resource utilization.
* **Target Audience:** Executive Leadership & Operations Management.
* **Entity Grain (One Row Represents):** One individual operational event / transaction record (inferred from schema).
* **Assumptions Made:** 
  1. The 54,966 records represent distinct, finalized patient encounters or billing events.
  2. Negative billing amounts represent legitimate credit memos, refunds, or financial adjustments rather than data corruption errors.
  3. Timestamps reflect system-recorded transaction dates rather than manual back-entry.

### Measure Definitions & Units
* **Gross Billing Amount:** The total monetary value assigned to patient records, expressed in US Dollars ($). This figure includes 106 negative credit/refund rows (minimum -$2,008.49, maximum $52,764.28, standard deviation $14,208.28).
* **Age:** The arithmetic mean of patient age across valid records, measured in years (ranging from 13 to 89 years, mean 51.54, median 52, standard deviation 19.61).
* **Time Windows:** Monthly aggregation from May 2019 through June 2024 (61 active admission months, 62 discharge months).

---

## 3. Core Financial & Operational Findings (Facts vs. Interpretations)

* **Fact:** Gross billing across the 54,966-record dataset stands at $1,404,068,339.23, featuring a mean billing amount of $25,544.31 and a median of $25,542.75.
  * *Interpretation:* The tight alignment between mean ($25,544.31) and median ($25,542.75), combined with a uniform distribution across medical conditions, suggests that billing models may rely on flat-fee schedules or standardized procedural coding rather than variable-acuity billing.
* **Fact:** Patient age is exceptionally stable over time, with a first-half mean age of 51.66 years and a second-half mean age of 51.41 years (a negligible period change of -0.47%).
  * *Interpretation:* The patient demographic base visiting the administration is static, indicating that marketing or regional referral patterns have neither aged upward nor captured younger demographic cohorts over the 5-year audit window.
* **Fact:** Insurance provider market share is virtually identical across all five major payers: Cigna (20.27%), Medicare (20.08%), UnitedHealthcare (20.04%), Blue Cross (19.93%), and Aetna (19.69%).
  * *Interpretation:* This uniform split strongly contradicts typical commercial healthcare portfolios where regional dominant payers or Medicare/Medicaid command distinct volume advantages.

---

## 4. Segment Mix, Period Comparison & Anomaly Audit

* **Segment Mix Balance:** 
  * *Gender:* Male accounts for 27,496 records (50.02%); Female accounts for 27,470 records (49.98%).
  * *Blood Types:* All 8 blood types hover between 12.38% (O-) and 12.55% (A-), showing absolute demographic neutrality.
  * *Medications:* Prescriptions (Lipitor, Ibuprofen, Aspirin, Paracetamol, Penicillin) each hold precisely 19.93% to 20.08% share.
* **Period Comparison (First Half vs. Second Half):**
  * *Billing Stability:* First-half mean billing was $25,611.31 compared to second-half mean billing of $25,477.30 (-0.52% change).
* **Anomaly & Boundary Audit:**
  * *Data Quality Flag:* Billing Amount contains 106 negative values (min: -$2,008.49). These represent credit adjustments or patient refunds embedded within the gross revenue figures.
  * *Boundary Completeness:* The start month of May 2019 contains 273 discharge records (vs. ~911 monthly average), and the end month of May 2024 (admission) contains 212 records while June 2024 (discharge) contains 22 records due to data extraction cutoff dates.

---

## 5. Strategic Recommendations (Benefit, Risk, Confidence & Falsifiability)

### Recommendation 1: Conduct a Synthetic Data & Schema Audit
* **Expected Benefit:** Eliminate false confidence in operational dashboards by verifying whether the dataset represents real clinical traffic or synthetic test data.
* **Risk:** Temporary disruption of analytical reporting workflows while underlying database connections are audited.
* **Confidence Level:** High (Rationale: The mathematical uniformity across independent categorical variables—such as blood type, medication assignment, and insurance share—is statistically anomalous in organic healthcare environments).
* **What Would Change My Mind:** Provision of primary electronic health record (EHR) audit logs demonstrating randomized clinical trial enrollment quotas or stratified sampling designs that intentionally balanced patient cohorts.

### Recommendation 2: Implement Granular Revenue Cycle Reconciliation for Credit Adjustments
* **Expected Benefit:** Isolate the 106 negative billing adjustment records ($2,008.49 max refund) to identify root causes of billing disputes and reduce revenue leakage.
* **Risk:** Additional workload for revenue cycle management (RCM) teams to re-tag credit memos.
* **Confidence Level:** Medium (Rationale: Negative adjustments represent a small fraction of total volume, but understanding their origin ensures accurate net revenue reporting).
* **What Would Change My Mind:** Automated ERP confirmation that all negative amounts are standard, recurring pharmaceutical rebate credits rather than patient-disputed billing errors.

### Recommendation 3: Transition Resource Allocation from Flat Averages to Acuity-Based Modeling
* **Expected Benefit:** Optimize clinical staffing and bed utilization by budgeting for true patient severity rather than assuming uniform monthly resource consumption.
* **Risk:** Initial resistance from department heads accustomed to static, historical budget allocations.
* **Confidence Level:** High (Rationale: Treating all medical conditions—from Asthma to Cancer—as having identical resource footprints misallocates critical care capacity).
* **What Would Change My Mind:** Detailed patient-level time-motion studies showing that nursing hours per patient day (HPPD) are genuinely invariant across diagnostic categories.

---

## 6. Data Limitations, Coverage Audit & What This Data Cannot Show

* **Full Dataset vs. Sample Transparency:** Statistical profiling and KPI calculations cover 100% of the cleaned dataset (54,966 rows). Visual charts (such as scatter plots analyzing Billing Amount vs. Age) render representative visual subsets for rendering performance while underlying aggregations remain complete.
* **Incomplete Boundary Months:** May 2019, May 2024, and June 2024 exhibit truncated record counts due to operational cutoffs and must be excluded from annualized run-rate calculations.
* **What This Data Cannot Show:**
  * It cannot show individual physician performance or department-level efficiency, as staff identifiers are absent.
  * It cannot measure clinical outcome quality or readmission rates, as longitudinal post-discharge tracking is not included in the transaction grain.
  * It cannot determine geographic or facility-specific bottlenecks, as location metadata is omitted from the schema.

---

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
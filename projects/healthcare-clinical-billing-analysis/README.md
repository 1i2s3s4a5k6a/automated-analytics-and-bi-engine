# Healthcare Clinical & Billing Operations — Executive Analytics Case Study

## 1. Executive Summary (Main Finding, Evidence & Immediate Action)

* **Main Finding:** Patient volume, billing generation, and clinical resource utilization across the enterprise exhibit an exceptionally uniform distribution across all demographic, diagnostic, and payer categories, indicating a synthetically generated or strictly quota-managed operational dataset. Gross billed revenue reached **$1,404,068,339.23** across **54,966** cleaned patient records over a 61-month observation window, maintaining a remarkably stable mean billing amount of **$25,544.31** per record.
* **Evidence:** Categorical splits for medical conditions (Arthritis at 16.77%, Diabetes at 16.77%, Hypertension at 16.65%, Obesity at 16.64%, Cancer at 16.63%, and Asthma at 16.55%), insurance providers (ranging from 19.69% to 20.27%), and blood types (ranging from 12.38% to 12.55%) show near-perfect uniformity. Furthermore, age distributions remain virtually identical between the first half (**51.66** years) and second half (**51.41** years) of the timeline, with a period change of **-0.47%**.
* **Immediate Action:** Executive leadership must treat baseline forecasting models built on this historical extract with caution. Operations management should establish rigorous data provenance audits to verify whether this uniformity stems from synthetic anonymization masks or systemic intake quotas before deploying capital allocation models based on these distributions.

---

## 2. Deliverable Scope, Entity Grain & Measure Definitions

* **Deliverable & Scope Confirmation:** Google Sheets Multi-Dashboard + Markdown Executive Report + GitHub Case Study, scheduled for delivery by **Fri Dec 25 2026 00:00:00 GMT+0000 (Greenwich Mean Time)**.
* **Decision Supported:** Analyze patient billing drivers, admission trends, and clinical resource utilization.
* **Target Audience:** Executive Leadership & Operations Management.
* **Entity Grain:** One row represents **one individual operational event / transaction record** (inferred from schema).
* **Full Dataset vs. Sample Transparency:** Statistical profiling and KPI calculations cover **100% of cleaned rows (54,966 records)**. Visual charts render representative visual subsets (such as 200-point scatter plots) where specified.
* **Measure Definitions & Units:**
  * **Billing Amount:** Gross sum of charges across 54,966 records (**$1,404,068,339.23**), inclusive of 106 negative credit/refund rows (minimum **-$2,008.49**, maximum **$52,764.28**, mean **$25,544.31**, median **$25,542.75**).
  * **Age:** Arithmetic mean of patient age across 54,966 valid records (**51.54** years, median **52**, range **13 to 89**, standard deviation **19.61**). Not summed.
  * **Time Windows:** Admission dates span May 8, 2019 to May 7, 2024 (61 total months); discharge dates span May 9, 2019 to June 6, 2024 (62 total months).

---

## 3. Core Financial & Operational Findings (Facts vs. Interpretations)

* **Fact:** Total gross revenue stands at **$1,404,068,339.23** derived from **54,966** operational records. 
  * *Interpretation:* While financial volume is high, the tight standard deviation (**$14,208.28**) relative to the mean (**$25,544.31**) and the absence of 3-standard-deviation outliers (**0** detected) suggest standard billing schedules are rigidly enforced without high-cost trauma or complex outlier variance typically seen in live hospital networks.
* **Fact:** Insurance provider share is balanced across Cigna (**20.27%**), Medicare (**20.08%**), UnitedHealthcare (**20.04%**), Blue Cross (**19.93%**), and Aetna (**19.69%**).
  * *Interpretation:* This reflects an idealized payer mix rather than organic market capture, reinforcing the hypothesis of synthetic test data or balanced testbed environments.
* **Fact:** Negative financial adjustments account for **106** records, totaling negative dollar amounts down to **-$2,008.49**.
  * *Interpretation:* These represent patient billing credits, insurance clawbacks, or post-discharge refunds, yet represent an infinitesimally small fraction (0.19%) of total transaction volume.

---

## 4. Segment Mix, Period Comparison & Anomaly Audit

* **Segment Mix Balance:** 
  * *Gender:* Male (**27,496** / **50.02%**) and Female (**27,470** / **49.98%**).
  * *Admission Type:* Elective (**33.61%**), Urgent (**33.46%**), and Emergency (**32.93%**).
  * *Test Results:* Abnormal (**33.54%**), Normal (**33.35%**), and Inconclusive (**33.11%**).
* **Period Comparison:** Comparing the first operational half to the second half reveals virtually flat temporal movement. Mean billing shifted by **-0.52%** (from **$25,611.31** to **$25,477.30**), and mean age shifted by **-0.47%** (from **51.66** to **51.41** years).
* **Boundary Completeness Warnings:** 
  * Admission Date incomplete end month: `2024-05` (**212** rows vs. ~**917** average monthly volume).
  * Discharge Date incomplete start month: `2019-05` (**273** rows vs. ~**911** average monthly volume).
  * Discharge Date incomplete end month: `2024-06` (**22** rows vs. ~**911** average monthly volume).

---

## 5. Strategic Recommendations (Benefit, Risk, Confidence & Falsifiability)

* **Recommendation 1: Audit Data Pipeline Provenance for Synthetic Artifacts**
  * **Expected Benefit:** Eliminates strategic planning errors caused by acting on randomized or uniformly distributed test data rather than actual patient demographics.
  * **Risk:** Operational friction if internal engineering teams must re-verify ETL ingestion pipelines and database extraction scripts.
  * **Confidence Level:** High — The mathematical uniformity across categorical variables (e.g., all 6 medical conditions sitting strictly between 16.55% and 16.77%) strongly points to synthetic generation.
  * **What Would Change My Mind:** Provision of raw electronic health record (EHR) audit logs confirming organic intake throttling and stratified scheduling quotas.

* **Recommendation 2: Implement Automated Anomaly Checks for Negative Billing Adjustments**
  * **Expected Benefit:** Recovers leakage from uncollected patient balances and catches erroneous credit memos before general ledger closing.
  * **Risk:** Minor administrative overhead for billing reconciliation specialists reviewing the 106 negative adjustment rows.
  * **Confidence Level:** Medium — While financial exposure is limited, establishing baseline financial controls is standard operational best practice.
  * **What Would Change My Mind:** Proof that all 106 negative values are automated ledger balancing entries executed strictly at fiscal year-end close.

---

## 6. Data Limitations, Coverage Audit & What This Data Cannot Show

* **Incomplete Boundary Months:** Analysis must account for truncated boundary windows in May 2019, May 2024, and June 2024, which lack full-month operational cycles.
* **Negative Value Adjustments:** Gross sums include **106** negative credit/refund rows that reduce the true net revenue baseline if not isolated.
* **What This Data Cannot Show:** 
  * It cannot show longitudinal patient health outcomes post-discharge, as grain is restricted to discrete operational events.
  * It cannot evaluate physician-level resource allocation, department-level staffing costs, or overhead margin distribution.
  * It cannot establish causal clinical efficacy between prescribed medications (Lipitor, Ibuprofen, Aspirin, Paracetamol, Penicillin) and recorded test results.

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
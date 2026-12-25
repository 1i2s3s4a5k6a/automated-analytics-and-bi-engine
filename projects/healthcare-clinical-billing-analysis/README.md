# Healthcare Clinical & Billing Operations — Executive Analytics Case Study

## 1. Executive Summary (Main Finding, Evidence & Immediate Action)

* **Main Finding:** Patient financial contributions, operational volumes, and clinical distributions across a multi-facility healthcare network exhibit near-perfect demographic and operational uniformity, driven by a gross billing volume of **$1,404,068,339.23** across **54,966** clean operational records.
* **Evidence:** Categorical segment shares across primary dimensions demonstrate extraordinary balance: Gender splits are exactly **50.02% Male** (27,496 records) and **49.98% Female** (27,470 records); Insurance Provider shares hover tightly between **19.69%** (Aetna) and **20.27%** (Cigna); and Medical Conditions distribute uniformly between **16.55%** (Asthma) and **16.77%** (Arthritis). Furthermore, gross billing totals include **106 negative adjustment rows** (minimum of -$2,008.49) against an overall mean billing amount of **$25,544.31**.
* **Immediate Action:** Institute automated anomaly monitoring for the 106 negative billing adjustment records to isolate credit/refund leakage, while decoupling operational capacity planning from uniform historical assumptions to prepare for localized patient surges.

---

## 2. Deliverable Scope, Entity Grain & Measure Definitions

* **Deliverable & Scope Confirmation:** This audit delivers the **Google Sheets Multi-Dashboard + Markdown Executive Report + GitHub Case Study** to support the decision of analyzing patient billing drivers, admission trends, and clinical resource utilization.
* **Target Audience & Deadline:** Executive Leadership & Operations Management. Target completion deadline: **Mon Dec 28 2026 00:00:00 GMT+0000 (Greenwich Mean Time)**.
* **Entity Grain:** One row represents **one individual operational event / transaction record** (inferred from schema), totaling exactly **54,966** clean rows across **15** attributes.
* **Measure Definitions & Units:**
  * **Billing Amount:** Gross sum of financial charges across 54,966 records, measured in USD ($), explicitly inclusive of 106 negative credit/refund adjustment rows (gross sum: $1,404,068,339.23; mean: $25,544.31; median: $25,542.75).
  * **Age:** Arithmetic mean of patient age across valid records, measured in years (mean: 51.54 years; median: 52; range: 13 to 89 years; standard deviation: 19.61).
  * **Time Windows:** Admission records span 61 boundary months from May 2019 to May 2024; discharge records span 62 boundary months from May 2019 to June 2024.
* **Assumptions:** Data generation patterns reflect standard enterprise healthcare operational logging, where synthetic or heavily standardized intake processes may account for the extreme uniformity observed across categorical dimensions.

---

## 3. Core Financial & Operational Findings (Facts vs. Interpretations)

* **Fact 1:** Gross billing across the 61-month operational window totals **$1,404,068,339.23**, with an average transaction value of **$25,544.31** and zero 3-sigma statistical outliers detected in age or billing distributions.
  * *Interpretation:* The tight clustering around the mean ($14,208.28 standard deviation) paired with uniform category splits suggests either highly standardized hospital billing tariffs or a synthetic data generation artifact.
* **Fact 2:** Patient age distributions remain remarkably stable across temporal halves, shifting by only **-0.47%** from a first-half mean of **51.66 years** to a second-half mean of **51.41 years**.
  * *Interpretation:* Core patient demographics have experienced zero structural aging or rejuvenation over the 5-year tracking window, indicating stable community catchment populations.
* **Fact 3:** Admission types distribute evenly across **Elective** (33.61%, 18,473 records), **Urgent** (33.46%, 18,391 records), and **Emergency** (32.93%, 18,102 records).
  * *Interpretation:* The network maintains balanced emergency and elective scheduling pipelines, preventing resource bottlenecks typically caused by acute care surges.

---

## 4. Segment Mix, Period Comparison & Anomaly Audit

* **Insurance Provider Mix:** Distribution is highly fragmented and balanced across five major carriers: Cigna (**20.27%** / 11,139 records), Medicare (**20.08%** / 11,039 records), UnitedHealthcare (**20.04%** / 11,014 records), Blue Cross (**19.93%** / 10,952 records), and Aetna (**19.69%** / 10,822 records).
* **Clinical & Medication Distribution:** Medical conditions show zero variance, led by Arthritis (**16.77%**) and Diabetes (**16.77%**), and floor-bounded by Asthma (**16.55%**). Medications mirror this exact parity, led by Lipitor (**20.08%**) and Ibuprofen (**20.05%**).
* **Period Comparison & Boundary Audit:** 
  * The dataset encompasses 100% of cleaned rows (**54,966 records**). Visual charts (such as the 200-point scatter plot of Billing Amount vs. Age) render a representative visual subset for UI performance.
  * Temporal boundaries contain expected start/end month partial-reporting artifacts: `Date of Admission` captures an incomplete end month in May 2024 (212 rows vs. ~917 monthly average), while `Discharge Date` captures incomplete boundary months in May 2019 (273 rows) and June 2024 (22 rows).
* **Negative Value Anomaly:** Exactly **106 negative values** exist in the `Billing Amount` column (minimum value: **-$2,008.49**), confirming that refunds and credit adjustments are embedded directly within gross revenue totals.

---

## 5. Strategic Recommendations (Benefit, Risk, Confidence & Falsifiability)

1. **Implement Automated Credit & Refund Auditing for Negative Billing Records**
   * **Expected Benefit:** Isolate and recover revenue leakage from the 106 negative billing adjustment rows ($2,008.49 max negative value), improving net financial reporting accuracy.
   * **Risk:** Operational friction with billing departments investigating legacy adjustment codes.
   * **Confidence Level:** High — Direct empirical observation of 106 negative transactional rows within the dataset.
   * **What Would Change My Mind:** Discovery that all 106 negative values are pre-reconciled accounting contra-entries with zero net financial impact.

2. **Transition from Uniform Capacity Planning to Dynamic Acuity Forecasting**
   * **Expected Benefit:** Prevent over-allocation of clinical staffing by eliminating the assumption that admission types and medical conditions remain perfectly balanced (33/33/33 splits) across seasonal peaks.
   * **Risk:** Potential temporary under-staffing if demand shifts unpredictably before dynamic models stabilize.
   * **Confidence Level:** Medium — While current splits are uniform, real-world healthcare demand is inherently volatile.
   * **What Would Change My Mind:** Longitudinal stability confirming that admission type ratios maintain less than 0.5% variance year-over-year.

3. **Establish Payer-Specific Margin Tracking Across the Top 5 Insurance Providers**
   * **Expected Benefit:** Identify whether reimbursement rates for Cigna (20.27%) versus Aetna (19.69%) yield disparate net operating margins despite equal volume distribution.
   * **Risk:** Data integration overhead when linking billing amounts to actual cash-collected tables.
   * **Confidence Level:** High — Volume parity across providers provides an ideal controlled baseline for margin analysis.
   * **What Would Change My Mind:** Payer contracts demonstrating identical flat-fee reimbursement schedules across all five carriers.

---

## 6. Data Limitations, Coverage Audit & What This Data Cannot Show

* **Full Dataset vs. Sample Transparency:** Statistical profiling and aggregation metrics cover **100% of cleaned rows (54,966 records)**. Visual charts (such as the 200-point scatter plot) utilize a representative visual subset to ensure optimal rendering performance.
* **Incomplete Boundary Months:** Temporal analyses must account for partial data collection at boundaries: May 2024 admission records (212 rows) and May 2019 / June 2024 discharge records (273 and 22 rows respectively) do not represent full operational months.
* **What This Data Cannot Show:** 
  * It cannot reveal individual patient longitudinal health outcomes beyond single operational stay events.
  * It lacks departmental cost-accounting data, meaning gross billing sums ($1.40B) cannot be equated to net hospital operating profit or departmental margins.
  * It does not capture physician-level productivity, facility room occupancy rates, or staffing ratios.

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

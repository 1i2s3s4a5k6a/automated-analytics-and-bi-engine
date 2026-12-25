# Executive Analytics Report: Healthcare Clinical & Billing Operations

## 1. Executive Summary
* **Project Scope & Sector:** Delivered for **Healthcare Clinical & Billing Operations** within the **Healthcare & Hospital Administration** sector, focusing on patient billing drivers, admission trends, and clinical resource utilization under GitHub repository slug `healthcare-clinical-billing-analysis`.
* **Dataset Scale:** Comprehensive evaluation of **54,966 clean patient records** spanning **15 operational columns**, capturing admissions from **May 8, 2019, through May 7, 2024**, and discharges through **June 6, 2024**.
* **Financial Footprint:** Cumulative gross billing volume stands at **$1,404,068,339.23**, with an overall mean billing amount of **$25,544.31** and a median of **$25,542.75**.
* **Core Operational Insight:** Patient volume and financial distributions demonstrate extreme uniformity across demographic, diagnostic, and payer dimensions, paired with a critical billing anomaly involving negative charges (**min: -$2,008.49**) that requires immediate auditing.

---

## 2. Key Performance Drivers & Metric Breakdown

### Patient Demographics & Clinical Presentation
* **Age Distribution:** Patient ages range from **13 to 89 years**, with a mean age of **51.54 years** and a median of **52 years** (Standard Deviation: **19.61**).
* **Gender Parity:** Utilization is perfectly balanced between **Male** (**27,496 patients**, **50.02%**) and **Female** (**27,470 patients**, **49.98%**) cohorts.
* **Blood Type Distribution:** Uniformly distributed across all 8 major groups, led by **A-** (**6,898 patients**, **12.55%**) and **A+** (**6,896 patients**, **12.55%**), down to **O-** (**6,804 patients**, **12.38%**).
* **Medical Conditions:** Evenly dispersed across 6 primary diagnoses, headed by **Arthritis** (**9,218 cases**, **16.77%**) and **Diabetes** (**9,216 cases**, **16.77%**), ranging down to **Asthma** (**9,095 cases**, **16.55%**).

### Financial & Operational Workflows
* **Insurance Providers:** Payer mix shows near-perfect equilibrium across 5 carriers, led by **Cigna** (**11,139 patients**, **20.27%**), **Medicare** (**11,039 patients**, **20.08%**), **UnitedHealthcare** (**11,014 patients**, **20.04%**), **Blue Cross** (**10,952 patients**, **19.93%**), and **Aetna** (**10,822 patients**, **19.69%**).
* **Admission Pathways:** Patient intake is evenly split among 3 pathways: **Elective** (**18,473 admissions**, **33.61%**), **Urgent** (**18,391 admissions**, **33.46%**), and **Emergency** (**18,102 admissions**, **32.93%**).
* **Diagnostic Test Results:** Laboratory and imaging outcomes span 3 categories: **Abnormal** (**18,437 results**, **33.54%**), **Normal** (**18,331 results**, **33.35%**), and **Inconclusive** (**18,198 results**, **33.11%**).
* **Medication Utilization:** Resource allocation across 5 primary pharmaceuticals is tightly grouped: **Lipitor** (**11,038 scripts**, **20.08%**), **Ibuprofen** (**11,023 scripts**, **20.05%**), **Aspirin** (**10,984 scripts**, **19.98%**), **Paracetamol** (**10,965 scripts**, **19.95%**), and **Penicillin** (**10,956 scripts**, **19.93%**).

---

## 3. Trend Momentum & Risk / Anomaly Signals
* **Billing Anomaly (Negative Charges):** The billing dataset exhibits a minimum charge of **-$2,008.49** alongside a maximum of **$52,764.28** (Standard Deviation: **$14,208.28**). Negative billing entries represent a direct risk to revenue integrity, signaling potential unapplied credits, billing system glitches, or flawed refund accounting.
* **Longitudinal Momentum Shifts:** Comparative analysis between the first and second halves of the dataset reveals slight negative momentum:
  * **Age Trend:** **-0.47%** shift in patient age distributions over time.
  * **Billing Trend:** **-0.52%** shift in billing amount velocity over time.
* **Diagnostic Uncertainty:** With **33.11%** of diagnostic test results categorized as **Inconclusive**, clinical workflows face potential inefficiencies, extended lengths of stay, and unnecessary repeat testing.

---

## 4. Prioritized Strategic Recommendations

### Action 1: Execute Revenue Cycle & Billing Audit
* **Action:** Launch an immediate forensic audit on all accounts containing negative billing values (reaching down to **-$2,008.49**) to isolate root causes—such as systemic ledger errors, manual adjustment entry flaws, or unverified patient refunds.
* **Expected Impact:** Safeguard revenue integrity, eliminate financial reporting distortion across the **$1,404,068,339.23** cumulative billing pool, and ensure precise ledger reconciliation.
* **Next Step:** Direct the billing operations and IT revenue teams to pull and review all transaction logs tied to negative charge accounts within 14 business days.

### Action 2: Optimize Diagnostic & Laboratory Pathways
* **Action:** Investigate the operational drivers behind the high volume of **Inconclusive** test results (**18,198 records**, **33.11%**) to streamline clinical decision-making and reduce resource waste.
* **Expected Impact:** Accelerate time-to-diagnosis, reduce average length of stay, and optimize clinical resource utilization across emergency, urgent, and elective workflows.
* **Next Step:** Partner with the chief medical officer and laboratory director to audit equipment calibration, testing protocols, and specimen handling procedures.

### Action 3: Deploy Payer-Specific Billing & Contracting Analytics
* **Action:** Capitalize on the balanced payer distribution (**Cigna**, **Medicare**, **UnitedHealthcare**, **Blue Cross**, and **Aetna** all hovering near **20%**) by establishing granular, payer-specific profitability and reimbursement velocity dashboards.
* **Expected Impact:** Identify margin leakage by insurance carrier, strengthen future contract negotiations, and reduce claims denial rates.
* **Next Step:** Integrate the dataset into GitHub (`healthcare-clinical-billing-analysis`) to power automated, continuous BI reporting for finance leadership.

---
## Visual Analytics Dashboard
### MONTHLY TOTAL BILLING AMOUNT TREND DAT
![01_executive_date_gender_1_monthly_total_billing_amount_trend_dat.png](charts/01_executive_date_gender_1_monthly_total_billing_amount_trend_dat.png)

### TOTAL BILLING AMOUNT SHARE BY GENDER
![01_executive_date_gender_2_total_billing_amount_share_by_gender.png](charts/01_executive_date_gender_2_total_billing_amount_share_by_gender.png)

### TOTAL BILLING AMOUNT BY BLOOD TYPE
![01_executive_date_gender_3_total_billing_amount_by_blood_type.png](charts/01_executive_date_gender_3_total_billing_amount_by_blood_type.png)

### MONTHLY RECORD VOLUME DATE OF ADMISSION
![01_executive_date_gender_4_monthly_record_volume_date_of_admissio.png](charts/01_executive_date_gender_4_monthly_record_volume_date_of_admissio.png)

### AVG AGE ACROSS MEDICAL CONDITION
![02_medical_admission_analysis_1_avg_age_across_medical_condition.png](charts/02_medical_admission_analysis_1_avg_age_across_medical_condition.png)

### TOTAL BILLING AMOUNT BY ADMISSION TYPE
![02_medical_admission_analysis_2_total_billing_amount_by_admission_type.png](charts/02_medical_admission_analysis_2_total_billing_amount_by_admission_type.png)

### TOTAL BILLING AMOUNT SHARE BY INSURANCE
![02_medical_admission_analysis_3_total_billing_amount_share_by_insuranc.png](charts/02_medical_admission_analysis_3_total_billing_amount_share_by_insuranc.png)

### BILLING AMOUNT VS AGE
![02_medical_admission_analysis_4_billing_amount_vs_age.png](charts/02_medical_admission_analysis_4_billing_amount_vs_age.png)

### MONTHLY RECORD VOLUME DISCHARGE DATE
![03_discharge_medication_break_1_monthly_record_volume_discharge_date.png](charts/03_discharge_medication_break_1_monthly_record_volume_discharge_date.png)

### AVG AGE ACROSS MEDICATION
![03_discharge_medication_break_2_avg_age_across_medication.png](charts/03_discharge_medication_break_2_avg_age_across_medication.png)

### TOTAL BILLING AMOUNT SHARE BY TEST RESULT
![03_discharge_medication_break_3_total_billing_amount_share_by_test_res.png](charts/03_discharge_medication_break_3_total_billing_amount_share_by_test_res.png)

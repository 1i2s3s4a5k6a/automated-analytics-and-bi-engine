# Kweku Issaka — Data Analyst & Analytics Automation Engineer

**Accra, Ghana** | **GitHub:** [1i2s3s4a5k6a](https://github.com/1i2s3s4a5k6a) | **Core Stack:** SQL, Python, Google Apps Script, Google Sheets BI, Excel, Power BI, Gemini API, GitHub REST API

---

## Professional Overview

Data Analyst combining **hands-on, domain-driven analytical rigor** (statistical profiling, relational SQL querying, Python exploratory data analysis, financial reconciliation, and field data quality management) with **end-to-end analytics automation engineering**.

Whether investigating a complex dataset manually from raw records or architecting automated ingestion, validation, and executive reporting pipelines, every deliverable is governed by strict data integrity, zero-estimation standards, and decision-first storytelling.

---

## Dual-Track Analytical Capabilities

### 1. Hands-On Data Analysis & Field Evaluation (Non-Automated Core)
* **Exploratory Data Analysis & Statistical Auditing:** Entity grain verification, distribution and skew profiling, IQR outlier detection, boundary-period completeness checks, and hypothesis validation using **Python (Pandas, NumPy)**, **SQL**, and **Excel / Google Sheets**.
* **Financial & Operational Reconciliation:** Multi-source ledger auditing, variance and margin analysis, refund/credit isolation, and row-level reconciliation across structured and semi-structured datasets.
* **Primary Data Collection & Survey Quality Assurance:** Enumerator and field supervision experience managing multi-region program outcome assessments, survey validation rules, and clean dataset compilation.
* **Executive Dashboarding & Decision Framing:** Translating raw operational metrics into interactive dashboards and structured recommendations quantified by expected benefit, implementation risk, confidence level, and falsifiability criteria.

### 2. Automated Analytics & BI Engineering (Production Pipeline)
* **Schema-Agnostic Ingestion & Quarantine Architecture:** Automated Google Drive and Gmail ingestion pipelines built in **Google Apps Script** that preserve immutable `Raw_Data`, standardize dates/currencies/strings into `Clean_Data`, deduplicate exact records, and route malformed rows to `Data_Exceptions` with explicit failure reasons.
* **Deterministic Profiling & Regression Integrity Gates:** Automated pre-publish validation verifying column data types, null counts, row reconciliation (`Raw = Clean + Quarantined`), and exact financial totals before any report or dashboard is released.
* **Filter-Reactive Multi-Dashboard Generation:** Programmatic generation of multi-tab BI dashboards featuring native interactive dropdown filters wired to live `QUERY` formulas, dynamic KPI scorecards, and validated high-resolution PNG chart exports.
* **AI-Assisted Executive Synthesis & Portfolio Publishing:** Prompt-injection-isolated **Gemini API** synthesis producing anonymized consulting-grade Markdown case studies, human-in-the-loop LinkedIn drafts, reproducibility manifests, and automated **GitHub REST API** publishing.

---

## Featured Case Studies

### [Healthcare Clinical & Billing Operations Analysis](./projects/healthcare-clinical-billing-analysis/README.md)
* **Scope & Scale:** Audited **55,500 raw patient encounter records**, deduplicating **534 exact duplicate rows** to establish **54,966 verified encounters** spanning **2019-05-08 to 2024-05-07** (**$1,404,068,339.23** in total gross billing; **$25,544.31** mean billing per encounter).
* **Methodology:** Combined deterministic Python/Apps Script statistical profiling, boundary-month completeness auditing (flagging partial May 2019 and May 2024 windows), negative billing credit isolation, and filter-reactive multi-dashboard visualization.
* **Key Findings:** Demonstrated uniform billing distributions (~$25.3k–$25.7k mean) across all six clinical conditions (`Arthritis`, `Asthma`, `Cancer`, `Diabetes`, `Hypertension`, `Obesity`) and three admission pathways (`Elective`, `Emergency`, `Urgent`), identifying synthetic/standardized rate-card behavior and isolating negative billing adjustments for revenue-cycle review.
* **Deliverables:** Interactive multi-tab BI dashboard with live dropdown filtering, validated PNG chart suite, reproducibility manifest, and executive case study.

---

## Technical Skills Matrix

| Domain | Tools & Methods |
| :--- | :--- |
| **Querying & Data Manipulation** | SQL (CTEs, Window Functions, Aggregations, Joins), Python (Pandas, NumPy), Google Sheets `QUERY` |
| **Automation & Engineering** | Google Apps Script, REST APIs (Gemini API, GitHub API), Time-Driven Triggers, JSON Manifests |
| **Visualization & BI** | Google Sheets Interactive Dashboards, Microsoft Excel (PivotTables, Power Query, XLOOKUP), Power BI |
| **Data Governance & QA** | Schema & Type Validation, Exception Quarantine, PII Anonymization, Regression Integrity Gates |
| **Research & Field Operations** | Survey Data Validation, Enumerator Supervision, Program Outcomes Assessment, Statistical Reporting |

---

## Governance & Quality Standard

**Every project in this repository is governed by four core engineering pillars (enforced via our internal 20-Rule Senior Data Analyst & Automation Charter):**
1. **Zero Estimation:** Missing or malformed records are quarantined—never imputed or guessed.
2. **100% Reconciliation:** Every metric and chart ties directly to verified `Clean_Data` totals.
3. **Interactive & Publication-Ready Visuals:** Explicit units, active date windows, comma-separated number formatting (zero scientific notation), and filter-reactive chart backing queries.
4. **Privacy & Security by Design:** Zero client names, PII, or credentials in public reports; untrusted data payloads isolated from AI system instructions.

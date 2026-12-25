# Samplesuperstore — Analytics Case Study

## Executive Summary

This executive case study provides an empirical evaluation of the Samplesuperstore dataset (`SampleSuperstore.csv`), covering retail and e-commerce operations. The underlying dataset initially contained 9,994 raw records. Following data governance procedures, 17 exact duplicates were identified and removed, leaving 9,977 deduplicated records for analysis. 

Total sales across all verified records stand at 2,296,195.77 Currency Not Stated, with an average sales value of 230.15 Currency Not Stated per transaction. There were 0 negative records totaling 0.00 Currency Not Stated. In terms of empirical provenance, the dataset does not appear synthetic; segment shares show natural non-uniform variation across operational, customer, regional, and product categories.

## Methodology & Checks Performed

The data hygiene and verification process followed deterministic data audit protocols. Specific data quality checks executed were:

- Exact row deduplication across all raw columns
- Duplicate key and schema integrity audit
- Negative Sales audit and exception flagging
- Categorical and numeric distribution check
- Text hygiene cleanup on person and organization names (preserving *_Original audit columns)

No near-duplicate pairs were removed where the first record was kept and true age is unknown (0 near-duplicate pairs removed; 0 surviving age conflict rows). The primary metric tracked is Sales, and the secondary operational metric tracked is Quantity.

## Financial & Operational Findings

### Overview Figures
- **Clean Records Analyzed:** 9,977
- **Total Sales:** 2,296,195.77 Currency Not Stated
- **Average Sales:** 230.15 Currency Not Stated
- **Negative Billing Records:** 0 (Total: 0.00 Currency Not Stated)
- **Average Length of Stay (Days):** 3.79
- **Minimum Length of Stay (Days):** 1

### Dimension Breakdowns

#### Ship Mode
- **Standard Class:** 5,955 records (59.69% share), 1,357,316.66 Currency Not Stated total value, 227.93 Currency Not Stated average value.
- **Second Class:** 1,943 records (19.47% share), 459,176.92 Currency Not Stated total value, 236.32 Currency Not Stated average value.
- **First Class:** 1,537 records (15.41% share), 351,380.48 Currency Not Stated total value, 228.61 Currency Not Stated average value.
- **Same Day:** 542 records (5.43% share), 128,321.71 Currency Not Stated total value, 236.76 Currency Not Stated average value.

#### Segment
- **Consumer:** 5,183 records (51.95% share), 1,160,832.74 Currency Not Stated total value, 223.97 Currency Not Stated average value.
- **Corporate:** 3,015 records (30.22% share), 706,070.20 Currency Not Stated total value, 234.19 Currency Not Stated average value.
- **Home Office:** 1,779 records (17.83% share), 429,292.83 Currency Not Stated total value, 241.31 Currency Not Stated average value.

#### Region
- **West:** 3,193 records (32.00% share), 725,255.74 Currency Not Stated total value, 227.14 Currency Not Stated average value.
- **East:** 2,845 records (28.52% share), 678,435.30 Currency Not Stated total value, 238.47 Currency Not Stated average value.
- **Central:** 2,319 records (23.24% share), 500,782.84 Currency Not Stated total value, 215.95 Currency Not Stated average value.
- **South:** 1,620 records (16.24% share), 391,721.89 Currency Not Stated total value, 241.80 Currency Not Stated average value.

#### Category
- **Technology:** 1,847 records (18.51% share), 836,154.09 Currency Not Stated total value, 452.71 Currency Not Stated average value.
- **Furniture:** 2,118 records (21.23% share), 741,306.48 Currency Not Stated total value, 350.00 Currency Not Stated average value.
- **Office Supplies:** 6,012 records (60.26% share), 718,735.20 Currency Not Stated total value, 119.55 Currency Not Stated average value.

#### Sub-Category
- **Phones:** 889 records (8.91% share), 330,007.10 Currency Not Stated total value, 371.21 Currency Not Stated average value.
- **Chairs:** 615 records (6.16% share), 327,777.78 Currency Not Stated total value, 532.97 Currency Not Stated average value.
- **Storage:** 846 records (8.48% share), 223,843.59 Currency Not Stated total value, 264.59 Currency Not Stated average value.
- **Tables:** 319 records (3.20% share), 206,965.67 Currency Not Stated total value, 648.80 Currency Not Stated average value.
- **Binders:** 1,522 records (15.26% share), 203,409.20 Currency Not Stated total value, 133.65 Currency Not Stated average value.
- **Machines:** 115 records (1.15% share), 189,238.67 Currency Not Stated total value, 1,645.55 Currency Not Stated average value.
- **Accessories:** 775 records (7.77% share), 167,380.31 Currency Not Stated total value, 215.97 Currency Not Stated average value.
- **Copiers:** 68 records (0.68% share), 149,528.01 Currency Not Stated total value, 2,198.94 Currency Not Stated average value.
- **Bookcases:** 228 records (2.29% share), 114,880.05 Currency Not Stated total value, 503.86 Currency Not Stated average value.
- **Appliances:** 466 records (4.67% share), 107,532.14 Currency Not Stated total value, 230.76 Currency Not Stated average value.
- **Furnishings:** 956 records (9.58% share), 91,682.98 Currency Not Stated total value, 95.90 Currency Not Stated average value.
- **Paper:** 1,359 records (13.62% share), 78,224.18 Currency Not Stated total value, 57.56 Currency Not Stated average value.
- **Supplies:** 190 records (1.90% share), 46,673.52 Currency Not Stated total value, 245.65 Currency Not Stated average value.
- **Art:** 795 records (7.97% share), 27,107.04 Currency Not Stated total value, 34.10 Currency Not Stated average value.
- **Envelopes:** 254 records (2.55% share), 16,476.38 Currency Not Stated total value, 64.87 Currency Not Stated average value.
- **Labels:** 363 records (3.64% share), 12,444.90 Currency Not Stated total value, 34.28 Currency Not Stated average value.
- **Fasteners:** 217 records (2.18% share), 3,024.25 Currency Not Stated total value, 13.94 Currency Not Stated average value.

## Data Quality & Limitations

- **Currency Unit:** The dataset does not specify the currency denomination (recorded as "Currency Not Stated").
- **Temporal Data:** Neither primary nor secondary date fields were detected (`primary_date: null`, `secondary_date: null`). As a result, time-series, seasonal trends, and boundary-month analyses cannot be evaluated from this extract.
- **Duplicates:** Exactly 17 raw duplicate records were removed during initial schema deduplication.
- **Operational Metrics:** Operational measures are restricted to Quantity and length-of-stay fields (average 3.79 days, minimum 1 day), with no supplementary performance tracking data present in the source file.

## Recommendations

1. **Clarify Metadata and Financial Currency:** Formally document the baseline currency denomination within source pipeline documentation to ensure accurate reporting across operating regions.
2. **Implement Temporal Tracking:** Capture order and shipment timestamps in future extracts to enable standard longitudinal and run-rate analysis.
3. **Upstream Ingestion Auditing:** Investigate the source of the 17 duplicate records removed during ingestion to prevent redundant rows from entering downstream data stores.

---
## Visual Analytics Dashboard
### Overview: Total Sales by Ship Mode (Currency Not Stated)
![Overview: Total Sales by Ship Mode (Currency Not Stated)](charts/01_overview_1_total_sales_by_ship_mode_currency_not_stated.png)

### Value Breakdown: Total Sales by Ship Mode (Currency Not Stated)
![Value Breakdown: Total Sales by Ship Mode (Currency Not Stated)](charts/02_value_breakdown_1_total_sales_by_ship_mode_currency_not_stated.png)

### Value Breakdown: Total Sales by Segment (Currency Not Stated)
![Value Breakdown: Total Sales by Segment (Currency Not Stated)](charts/02_value_breakdown_2_total_sales_by_segment_currency_not_stated.png)

### Value Breakdown: Total Sales by Region (Currency Not Stated)
![Value Breakdown: Total Sales by Region (Currency Not Stated)](charts/02_value_breakdown_3_total_sales_by_region_currency_not_stated.png)

### Operations: Average Quantity by Ship Mode
![Operations: Average Quantity by Ship Mode](charts/03_operations_1_average_quantity_by_ship_mode.png)

### Operations: Average Quantity by Region
![Operations: Average Quantity by Region](charts/03_operations_2_average_quantity_by_region.png)

### Operations: Average Sales by Category (Currency Not Stated)
![Operations: Average Sales by Category (Currency Not Stated)](charts/03_operations_3_average_sales_by_category_currency_not_stated.png)

### Data Quality: Audit Exceptions & Data Quality Flags by Category
![Data Quality: Audit Exceptions & Data Quality Flags by Category](charts/04_data_quality_1_audit_exceptions_data_quality_flags_by_catego.png)
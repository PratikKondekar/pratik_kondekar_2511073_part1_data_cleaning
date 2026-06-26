# Business Data Cleaning, Validation & Excel Reporting

**Student:** Pratik Kondekar  
**Role:** Business Analyst (Retail Sales Data)

---

## 1. Problem Summary

A retail company exported order-level sales data from multiple internal systems. The raw export (`raw_orders.xlsx`) contained common real-world data quality issues — inconsistent text formatting, multiple date formats, duplicate records, missing values, invalid discounts, sales/profit calculation mismatches, and inconsistent order/payment statuses. The goal of this project was to clean and validate the dataset, document every issue and decision made, and produce business-ready Excel summary reports for management review.

---

## 2. Dataset Description

- **File:** `data/raw_orders.xlsx`
- **Rows:** 932 order-level records
- **Columns:** 21 fields including `order_id`, `order_date`, `ship_date`, `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `product_name`, `ship_mode`, `quantity`, `unit_price`, `discount`, `sales`, `cost`, `profit`, `payment_status`, and `order_status`.
- Data simulates a multi-system retail order export across Indian states/cities, spanning orders from 2024-2025.

---

## 3. Tools Used

- **Microsoft Excel / openpyxl** — for building the cleaned dataset, data quality report, and pivot summary report with formulas, formatting, and multiple sheets.
- **Python (pandas)** — for data cleaning logic, validation rule application, and aggregation prior to writing into Excel.
- **Matplotlib** — for generating readable table screenshots of the raw data, cleaned data, and pivot outputs.

---

## 4. Cleaning Steps Performed

1. **Text standardization** — Trimmed extra/leading/trailing spaces, collapsed double spaces, and standardized casing (e.g., "HOME OFFICE", "home office" → "Home Office") across all text fields: `customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`.
2. **Date cleaning** — Parsed four different date formats (`DD Mon YYYY`, `MM/DD/YYYY`, `DD-MM-YYYY`, `YYYY-MM-DD`) found in `order_date` and `ship_date`, and standardized both to `YYYY-MM-DD`.
3. **Duplicate handling** — Removed 20 exact duplicate rows. Flagged (not deleted) 12 `order_id`s that repeated with conflicting data, for manual review.
4. **Missing value handling** — Filled missing `region` and `ship_mode` with `"Unknown"`; filled missing `discount` with `0` only where other sales fields were valid.
5. **Discount validation** — Converted percentage-string discounts (e.g., "70%") to decimals; flagged negative discounts and discounts above 80% as invalid.
6. **Calculated columns** — Added `shipping_delay_days`, `cleaned_discount`, `calculated_sales`, `calculated_profit`, `profit_margin`, `order_month`, `order_year`, and `data_quality_flag`.

Full details are documented in [`outputs/cleaning_log.md`](outputs/cleaning_log.md).

---

## 5. Business Rules Applied

| Rule Area | Action Taken |
|---|---|
| Missing region | Filled as "Unknown", flagged |
| Missing ship_mode | Filled as "Unknown", flagged |
| Missing discount | Treated as 0 only if other sales fields valid |
| Negative discount | Flagged as invalid |
| Discount above 80% | Flagged as invalid |
| Cancelled orders | Excluded from completed sales summary |
| Failed payments | Excluded from completed sales summary |
| Refunded orders | Summarized separately |
| Ship date before order date | Flagged as invalid shipping record |

---

## 6. Summary of Data Quality Issues Found

- 20 exact duplicate rows
- 12 duplicate order IDs with conflicting information
- 25 missing region values, 21 missing ship_mode values, 18 missing discount values
- 15 negative discount values, 4 discount values above the allowed 80% range
- 21 records with ship date earlier than order date
- 59 records with a sales/calculated-sales mismatch greater than ±1

Final breakdown of the cleaned dataset (912 rows after deduplication):
- **Clean:** 829 records
- **Warning:** 43 records
- **Invalid:** 40 records

Full detail available in [`outputs/data_quality_report.xlsx`](outputs/data_quality_report.xlsx).

---

## 7. Summary of Final Pivot Reports

`outputs/pivot_summary.xlsx` includes 6 pivot views:
1. Sales & Profit by Region
2. Sales & Profit by Category & Sub-Category
3. Order Count by Ship Mode
4. Profit Margin by Customer Segment
5. Refunded / Cancelled / Failed Orders by Region
6. Monthly Sales Trend

Highlights:
- **West** region generated the highest total sales (₹18.03L) among completed orders, closely followed by South and East.
- **East** region had the highest total profit (₹5.34L) despite not having the highest sales — indicating stronger margins there.
- **Corporate** segment had the highest profit margin (29.6%), while **Consumer** had the lowest (27.7%).
- Office Supplies and Technology categories were the largest contributors to completed sales.

---

## 8. Key Business Insights

- Profit margins are fairly consistent (27–30%) across all customer segments, suggesting no single segment is dramatically more profitable, but Corporate and Home Office customers are slightly more valuable per sale.
- Around 15.5% of all orders (Cancelled + Returned) did not result in a completed sale, which is a meaningful share of total volume worth investigating from an operations standpoint.
- A noticeable number of records (40 invalid + 43 warning, ~9% of the dataset) have data quality concerns serious enough to warrant review before being used for financial decision-making.
- Shipping delays vary across orders; a small number of records showed an impossible negative shipping delay (ship date before order date), pointing to a likely upstream data entry error in the source systems.

---

## 9. Assumptions and Limitations

- Date format ambiguity was resolved using a fixed priority order across four known patterns; any unseen pattern may not have parsed correctly.
- Discounts above 80% were assumed to be data errors rather than legitimate large promotions, based on general business judgment.
- Duplicate order IDs with conflicting data: the first occurrence was kept as primary, and the remainder were flagged for human review rather than independently verified.
- Root cause of the 59 sales/calculated-sales mismatches was not individually investigated.
- No external master data (price lists, customer master, product catalog) was available to cross-validate `unit_price`, `customer_id`, or `product_name`.

Full details in [`outputs/cleaning_log.md`](outputs/cleaning_log.md).

---

## 10. Screenshots Included

| File | Description |
|---|---|
| `screenshots/raw_data_preview.png` | Raw dataset before cleaning |
| `screenshots/cleaned_data_preview.png` | Cleaned dataset with calculated columns |
| `screenshots/pivot_summary_1.png` | Sales & Profit by Region |
| `screenshots/pivot_summary_2.png` | Profit Margin by Customer Segment |

---

## Repository Structure

```
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx
│   └── cleaned_orders.xlsx
├── outputs/
│   ├── data_quality_report.xlsx
│   ├── pivot_summary.xlsx
│   └── cleaning_log.md
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```

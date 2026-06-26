# Cleaning Log — Retail Order Data

## 1. List of Issues Found

1. **Inconsistent text formatting** across `customer_name`, `segment`, `region`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status` — including extra/leading/trailing spaces, double spaces, mixed case (UPPERCASE, lowercase, Title Case), and inconsistent category naming.
2. **Inconsistent date formats** in `order_date` and `ship_date` — four different formats were present: `DD Mon YYYY` (e.g. "21 Jul 2024"), `MM/DD/YYYY`, `DD-MM-YYYY`, and `YYYY-MM-DD`.
3. **Exact duplicate rows** — 20 fully identical rows found in the raw dataset.
4. **Duplicate order IDs with conflicting data** — 12 `order_id` values appeared more than once with differing sales, status, or date values.
5. **Missing values** — `region` (25 missing), `ship_mode` (21 missing), `discount` (18 missing).
6. **Invalid discount values** — 15 negative discount values and 4 discount values stored as percentage strings ("70%", "85%") that converted to values above the allowed range (>80%).
7. **Ship date earlier than order date** — 21 records had a shipping date that occurred before the order date, which is logically invalid.
8. **Sales calculation mismatches** — 59 records where the recorded `sales` value did not match `quantity × unit_price × (1 − discount)` within a tolerance of ±1.
9. **Order status / payment status inconsistencies** — Cancelled orders, Failed payments, and Refunded orders were mixed into the dataset without separation, which would distort a "completed sales" summary if not handled.

---

## 2. Cleaning Actions Performed

- Trimmed leading/trailing whitespace and collapsed multiple internal spaces to one, using TRIM-equivalent logic, across all text fields.
- Standardized casing for `segment`, `region`, `category`, `sub_category`, `ship_mode`, `payment_status`, and `order_status` to a consistent Title Case convention (e.g., "HOME OFFICE" / "home office" → "Home Office").
- Standardized `customer_name` to Title Case after trimming and de-duplicating internal spaces.
- Parsed all four detected date formats and converted `order_date` and `ship_date` into a single standardized `YYYY-MM-DD` date format.
- Created a new `shipping_delay_days` column = `ship_date − order_date` (in days).
- Removed the 20 exact duplicate rows entirely.
- For the 12 duplicate `order_id`s with conflicting information, kept the **first occurrence** and flagged all subsequent occurrences for manual review (not deleted silently).
- Converted discount values stored as percentage strings (e.g., "70%") into decimal form (0.70).
- Created a `cleaned_discount` column holding the standardized discount value, and a `discount_invalid_flag` marking values that are negative or exceed the allowed maximum of 80% (0.8) as "Invalid."
- Filled missing `discount` values with `0`, but only where `quantity`, `unit_price`, and `sales` were all otherwise valid/non-missing.
- Filled missing `region` and `ship_mode` values with `"Unknown"` and retained a count of how many were filled for the quality report.
- Added calculated/audit columns: `calculated_sales`, `calculated_profit`, `profit_margin`, `order_month`, `order_year`, and `data_quality_flag`.
- Added a `contributes_to_completed_sales` boolean column so that Cancelled orders and Failed payments can be cleanly excluded from completed-sales pivot summaries without deleting the underlying rows.

---

## 3. Business Rules Applied

| Rule Area | Action Taken |
|---|---|
| Missing `region` | Filled as "Unknown" and flagged in quality report (25 records) |
| Missing `ship_mode` | Filled as "Unknown" and flagged in quality report (21 records) |
| Missing `discount` | Treated as 0, only because all other sales fields (`quantity`, `unit_price`, `sales`) were valid for these 18 records |
| Negative discount | Flagged as invalid (15 records) — value retained but `discount_invalid_flag = "Invalid"` |
| Discount above allowed range (>80%) | Flagged as invalid (4 records, were stored as "70%"/"85%" percentage strings) |
| Cancelled orders | Excluded from the completed sales summary via `contributes_to_completed_sales = False` (145 records) |
| Failed payments | Excluded from the completed sales summary via `contributes_to_completed_sales = False` (69 records) |
| Refunded orders | Summarized separately in the Pivot Summary report's "Issues by Region" sheet (71 records) |
| Ship date before order date | Flagged as an invalid shipping record via negative `shipping_delay_days` (21 records) |

---

## 4. Assumptions Made

- Where a date string could match more than one format pattern ambiguously (e.g., "07/09/2024" could be July 9 or September 7), formats were applied in this priority order: `DD Mon YYYY` → `MM/DD/YYYY` → `DD-MM-YYYY` → `YYYY-MM-DD`, based on which pattern the string matched first. This is consistent with the most common format seen for each respective pattern style in the raw data.
- A discount value exceeding 80% was treated as a data entry/formatting error (the two percentage-string discounts of 70% and 85% included) rather than a legitimate business discount, since no business context suggested discounts that high were valid.
- For duplicate `order_id`s with conflicting details, the first occurrence in the original row order was assumed to be the "primary" record, with later occurrences flagged for human review rather than assumed to be the correct version.
- Missing discount was only assumed to be 0 (no discount applied) when every other sales-related field was present and valid — to avoid masking deeper data quality problems with a default value.
- `calculated_sales` and `calculated_profit` were added as new audit columns rather than overwriting the original `sales`/`profit` values, so that the original recorded figures are preserved for comparison and audit purposes.

---

## 5. Records Removed

- **20 exact duplicate rows** were removed entirely from the dataset (fully identical across all columns).
- No other rows were deleted. All other identified issues (invalid discounts, ship-date inconsistencies, duplicate order IDs with conflicts, missing values) were **flagged**, not deleted, in line with the requirement not to silently remove conflicting records.

---

## 6. Records Flagged

- **12 records** flagged as `DUPLICATE_ID_FLAGGED_FOR_REVIEW` (duplicate `order_id` with conflicting field values).
- **15 records** flagged `Invalid` for negative discount values.
- **4 records** flagged `Invalid` for discount values above the allowed 80% range.
- **21 records** flagged `Invalid` for having a ship date earlier than the order date.
- **59 records** flagged `Warning` for a sales/calculated-sales mismatch greater than ±1.
- Overall `data_quality_flag` breakdown on the final cleaned dataset (912 rows after removing exact duplicates):
  - **Clean:** 829 records
  - **Warning:** 43 records
  - **Invalid:** 40 records

---

## 7. Limitations of the Cleaning Process

- Date parsing relied on pattern-matching across four known formats; if any date string used a format not seen in the sample of the data Claude inspected, it may have been parsed incorrectly or marked as missing without a human noticing.
- The decision to keep the "first occurrence" for conflicting duplicate `order_id`s is a simplifying assumption — a deeper investigation (e.g., checking timestamps, source system, or contacting the source team) would be needed to determine which record is actually correct.
- The 80% discount ceiling used to flag invalid discounts is a reasonable business assumption made for this exercise, not a confirmed company policy; the actual organization may have a different official maximum discount threshold.
- Rows flagged as "Warning" for sales/calculated_sales mismatches were not individually investigated line-by-line; the mismatch could stem from rounding, a different discount being applied at the time of sale, or a separate data entry error — root cause was not determined for each case.
- This cleaning process did not attempt to validate `customer_id`, `product_name`, or pricing data against any external master list (e.g., checking that `unit_price` matches the official price list for that product), since no such reference data was provided.

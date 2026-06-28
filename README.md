# Data Cleaning and Analysis Project

## Problem Summary
This project focuses on cleaning a retail sales dataset that contains multiple data quality issues such as missing values, duplicates, inconsistent formats, and incorrect calculations. The goal is to make the dataset clean and ready for analysis so it can be used for business reporting.

---

## Dataset Description
The dataset contains order-level data including customer details, product categories, sales values, discounts, and order status. It has 933 rows and includes fields like region, ship mode, order date, discount, quantity, and profit.

---

## Tools Used
- Microsoft Excel
- Excel formulas (IF, OR, COUNTIF, COUNTIFS)
- Pivot tables
- Basic data cleaning functions (TRIM, PROPER, SUBSTITUTE)

---

## Cleaning Steps Performed
- Removed extra spaces and fixed text formatting
- Standardized text fields (customer, category, segment, etc.)
- Filled missing values in region and ship mode
- Cleaned and validated discount values
- Converted dates into proper format
- Identified and removed exact duplicate rows
- Flagged duplicate order IDs with conflicts
- Created calculated columns (sales, profit, margin, etc.)
- Created data quality flag column

---

## Business Rules Applied
- Missing region → filled with "Unknown"
- Missing ship_mode → filled with "Unknown"
- Missing discount → treated as 0 when valid
- Negative discount → marked as invalid
- Discount above 50% → marked as invalid
- Cancelled orders → excluded from sales
- Failed payments → excluded from sales
- Refunded orders → analyzed separately
- Ship date before order date → marked as invalid

---

## Data Quality Issues Found
- Missing values in several columns
- Duplicate records and repeated order IDs
- Invalid discount values (negative and too high)
- Date issues (incorrect or reversed dates)
- Inconsistent text formats
- Sales and profit mismatches

---

## Pivot Reports Created
- Sales and profit by region
- Sales by category and sub-category
- Order count by ship mode
- Profit margin by segment
- Failed/cancelled/refunded orders by region
- Monthly sales trend

Sorting and filtering were applied in some pivots for better analysis.

---

## Key Insights
- Some regions generate higher sales compared to others
- Technology and office supplies categories perform better
- Standard shipping is the most used method
- Certain customer segments have higher profit margins
- Refunds and cancellations affect revenue in some regions
- Sales vary across different months

---

## Assumptions and Limitations

### Assumptions
- Maximum discount allowed is 50%
- Missing discount means no discount (0)
- Cancelled and failed orders do not count as revenue

### Limitations
- Data accuracy depends on source system
- Some duplicate records require manual validation
- Business rules are based on general assumptions

---

## Screenshots Included
- Raw data preview
- Cleaned data preview
- Pivot summary (2 screenshots)

---

## Final Output
- Cleaned dataset ready for use
- Data quality report created
- Pivot summaries generated
- All issues documented

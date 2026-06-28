1. List of Issues Found
During analysis of the raw dataset, the following data quality issues were identified:

i. Text Formatting Issues

Inconsistent casing (e.g., "consumer", "CONSUMER", "Consumer")
Extra spaces and leading/trailing spaces
Inconsistent category and sub-category naming

ii. Missing Values

Missing values in:

region
ship_mode
discount
Date fields in some cases

iii. Discount Issues

Negative discount values (e.g., -0.19, -0.23)
Discounts above acceptable range (e.g., 70%, 85%)
Missing discount values
Mixed formats (percentage vs decimal)

iv. Date Issues

Inconsistent date formats
Invalid or unrecognized date values
Ship date occurring before order date

v. Duplicate Data Issues

Exact duplicate rows (fully identical records)
Duplicate order_id values with conflicting data


vi. Order & Payment Status Issues

Inconsistent casing (e.g., "completed", "Completed")
Logical conflicts:

Paid + Cancelled
Refunded + Completed


vii. Calculation Issues

Sales values not matching expected calculation:
quantity × unit_price × (1 − discount)
Profit mismatches with cost

============================================

2. Cleaning Actions Performed
The following cleaning steps were applied:

i. Text Standardization

Converted all text fields to Proper Case using Excel functions
Removed extra spaces using TRIM and SUBSTITUTE
Standardized category and segment naming

ii. Missing Value Handling

region → replaced with "Unknown"
ship_mode → replaced with "Unknown"
discount → replaced with 0 only when other values were valid


iii. Discount Cleaning

Converted percentage values (e.g., 70%) to decimal form
Flagged:

Negative values
Values greater than 0.5 (50%)


Created a new column: cleaned_discount


iv. Date Standardization

Converted all date fields to valid Excel date format
Identified invalid or missing dates
Created shipping_delay_days column


v. Duplicate Handling

Identified exact duplicate rows
Removed exact duplicates safely
Identified duplicate order_id records with differences
Flagged conflicting records instead of deleting


vi. Calculated Columns Created

cleaned_discount
calculated_sales
calculated_profit
profit_margin
shipping_delay_days
order_month
order_year
data_quality_flag

=========================

3. Business Rules Applied

i. Missing Region Handling

Issue: Some records had missing or blank values in the region column.
Action Taken: Missing values were replaced with "Unknown"
Flagging: These records were flagged as Warning in data_quality_flag.


ii. Missing Ship Mode Handling

Issue: Missing or inconsistent ship_mode values.
Action Taken: Missing values were replaced with "Unknown"
Flagging: Flagged as Warning

iii. Missing Discount Handling

Issue: Some records had missing discount values.
Action Taken: Missing discounts were set to 0 only when: Quantity, unit price, and cost values were valid, Otherwise flagged as invalid
Flagging:
Valid rows → Clean Data
Invalid rows → Invalid

iv. Negative Discount Handling

Issue: Negative discount values detected (e.g., -0.19, -0.23).
Action Taken: These records were flagged as invalid
Flagging: Marked as Invalid


v. Discount Above Allowed Range

Issue: Some discount values were unusually high (e.g., 70%, 85%).
Action Taken: Discounts above 50% (0.5) were flagged as invalid
Flagging: Marked as Invalid


vi. Cancelled Orders Handling

Issue: Orders marked as Cancelled
Action Taken: These orders were retained in dataset, Excluded from final completed sales analysis

Handling: Filtered out in pivot reports


vii. Failed Payments Handling

Issue: Orders with payment_status = Failed
Action Taken:Excluded from completed sales calculations
Handling:Excluded in final summaries


viii. Refunded Orders Handling

Issue: Orders marked as Refunded
Action Taken:Retained in dataset, Summarized separately in reports
Handling: Separate pivot reporting


ix. Ship Date Before Order Date

Issue: Some records had ship_date < order_date
Action Taken:Flagged as invalid shipping records
Flagging: Marked as Invalid


As part of Task 3 we have flagged the invalid dates and ship date is before order date in Date flag column using below formula

=IF(OR(NOT(ISNUMBER(C2)),NOT(ISNUMBER(F2))),"Invalid",IF(F2<C2,"Ship dates earlier than order dates","Valid"))

In Final Data quality check column combied with date flag created below clean data with below formula

=IF(P2<0,"Invalid",IF(P2>0.5,"Invalid",IF(OR(V2="Invalid",V2="Ship dates earlier than order dates"),"Invalid",IF(OR(G2="Unknown",M2="Unknown",P2=0),"Warning","Clean"))))

Addintionally

calculate Sales flag where Order status as cancelled and Payment failed as exclude with below formlula
=IF(OR(U2="Cancelled",T2="Failed"),"Exclude","Include")

refund_flag when the payment is refunded
=IF(T2="Refunded","Refunded","Normal")

================================

4. Assumptions Made

Maximum valid discount assumed as 50% (0.5)
Missing discount interpreted as no discount (0) when other fields were valid
Records with missing region or ship_mode are still usable for analysis
Cancelled and failed transactions do not contribute to revenue
Refunded transactions are important for separate analysis

=============================

5. Records Removed

20 exact duplicate rows were identified and removed
Only rows that were completely identical across all columns were deleted
No conflicting records were removed

======================

6. Records Flagged

24 records flagged due to duplicate order_id with conflicting data
Records flagged as:

Invalid (critical issues like discount or date errors)
Warning (missing or filled values)

======================================

7. Limitations of the Cleaning Process

Some assumptions (e.g., discount max 50%) are based on general business knowledge
Cannot confirm correctness of original data values (source system limitations)
Duplicate order_id conflicts require manual business validation
Text standardization may not fully capture all naming inconsistencies
Some calculation mismatches may depend on business-specific pricing rules not provided




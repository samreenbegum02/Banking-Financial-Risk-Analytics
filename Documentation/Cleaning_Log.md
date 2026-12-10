# Data Cleaning Log

## Customer_Details

- Removed 5 duplicate customer records.
- Replaced missing Monthly_Income values with the average income.
- Validated Customer_ID uniqueness.
- Verified Branch_ID relationships.

## Loan_Applications

- Standardized Loan_Status values.
- Corrected inconsistent status labels.
- Verified Customer_ID relationships.
- Verified Branch_ID relationships.

## Repayment_History

- Retained missing Payment_Date records because they represent unpaid or pending repayments.
- Created Outstanding_Amount column.
- Created Overdue_Days column.
- Created Risk_Category column.
- Created Repayment_Category column.

## Branch_Details

- Verified Branch_ID uniqueness.
- Confirmed branch relationships with customer and loan data.

## Validation Summary

- Customer_ID unique and validated.
- Loan_ID unique and validated.
- Repayment_ID unique and validated.
- Branch_ID unique and validated.
- Dataset prepared for Power BI reporting.
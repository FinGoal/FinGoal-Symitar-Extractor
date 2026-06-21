# Extract Schema / Data Dictionary

This document outlines the enumerated mappings and values outputted by `FINGOAL.EXTRACT` into the CSV file.

## `accountType` Values
Determined by dynamic configurations in `FG.TYPES` or defaults.
- `checking`
- `savings`
- `creditCard`
- `loan`
- `investments`
- `businessChecking`
- `businessSavings`
- `businessCreditCard`
- `businessLoan`

## `settlement` Values
Based on the `BALANCECHANGE` of the transaction.
- `debit` (If balance change is negative for Shares, or positive for Loans)
- `credit` (If balance change is positive for Shares, or negative for Loans)

## `status` Values
- `reversed`
- `rejected`
- `completed` (Default for processed transactions)
- `cancelled`
- `suspended`

## Note on `original_description`
The `original_description` is a combination of up to 10 `COMMENT` records or the root `DESCRIPTION` record on the transaction. The CSV serialization ensures that internal quotes are properly escaped to prevent parsing errors on the FinGoal backend.

# Reconcile

The **Reconcile** tab compares postings for an account with a bank statement. Mark the statement transactions, enter the statement balances, and process only when the difference is zero.

> **Screenshot placeholder — Statement Reconciliation:** Place a screenshot of the Reconcile tab with an account selected. Show the statement options, posting grid, selected-account totals, Difference, and Export report button. Mask account names and all transaction and financial data.

## Start a reconciliation

1. Select the **Add** quick action to start a new reconciliation.
2. Select the **Account** whose statement you are reconciling. The first available account is selected by default.
3. Set **Beginning** and **Ending** to the statement period, then enter **Balance Start** and **Balance End** from the statement. The dates default to the current calendar month's first and last days; review them before continuing.

Changing the account or **Ending** date reloads the available postings. The list includes unreconciled postings dated on or before the ending date; older unreconciled items may appear even if they precede the **Beginning** date. Review each posting's date before marking it.

## Match statement transactions

Use the checkbox beside each posting to mark it as reconciled. The grid shows:

| Column | Description |
| --- | --- |
| **Date** | Posting date. |
| **Reference** | Posting reference or description. |
| **Bank match** | Matching bank-transaction identifier, when available. |
| **Deposited** | Deposit amount. |
| **Withdrawel** | Withdrawal amount; the current screen spells the heading this way. |

The count beneath the grid shows how many items are marked. The totals panel shows the selected **Deposited** and **Withdrawn** amounts and the **Difference** (labeled **Diffrence** in the current screen).

> **Screenshot placeholder — Matched postings:** Show several statement-matched postings checked, the item count, deposit and withdrawal totals, and a zero Difference. Mask dates, references, bank-match identifiers, account details, and amounts.

If matches have been staged from Bank Connections, matching postings are selected automatically and a status message reports how many were applied. Review these selections before processing; bank-match links are not saved until the reconciliation is processed. Any matches that could not be applied remain staged for review.

## Balance and process

The **Difference** calculation is:

`Balance Start + Deposited + interest income - service charges - Balance End - Withdrawn`

The current Reconcile screen does not provide fields for entering interest income or service charges. For a new reconciliation, those adjustments start at zero.

The **Process** action is enabled only when the beginning and ending dates and account are set, the Difference is zero, at least one positive deposit or withdrawal is included, and you have **Write Accounting** permission. Review the checked postings and both statement balances, then select **Process** to save the reconciliation. After a successful save, the form is cleared.

## Saved reconciliations and reports

Opening a saved reconciliation displays its statement details and postings read-only. Select **Export report** to save its report as a CSV file. The report includes account and statement details, posting dates and references, deposit and withdrawal amounts, and available bank-match information. An unsaved reconciliation cannot be exported.

> **Screenshot placeholder — Export report:** Show the Export report button and the CSV save dialog for a saved reconciliation. Mask account details and the local file path.

## Troubleshooting

- **No postings appear:** Confirm the account and **Ending** date. The list includes only unreconciled postings up to that date.
- **Difference is not zero:** Recheck the statement balances and the checked postings. The Difference must be zero before processing.
- **Process is unavailable:** Confirm you have **Write Accounting** permission, the dates and account are set, and at least one positive deposit or withdrawal is checked.
- **A staged bank match is missing:** Confirm the mapped account and statement dates. Review the status message; unmatched items remain staged and are not linked until processing succeeds.
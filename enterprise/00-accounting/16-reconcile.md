# Reconcile

Use the **Reconcile** tab in Payables to reconcile cash-account postings with a bank statement. The tab lists saved reconciliations. Start a new reconciliation or select a saved one from the list to review it.

![Saved statement reconciliations showing account, statement dates, balances, deposits, and withdrawals.](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_ReconcileList.png)

## Start a reconciliation

1. Select **Add** in the Payables quick actions. Creating a reconciliation requires **Write Accounting** permission.
2. The **Statement Reconciliation** window opens. Select the **Account** you are reconciling; the first available account is selected by default.
3. Enter the statement's **Beginning** and **Ending** dates and **Balance Start** and **Balance End**. The dates default to the first and last day of the current month, and the balances default to zero.
4. Review the unreconciled postings loaded for that account. Changing the account or **Ending** date reloads the postings.

The posting list includes unreconciled transactions dated on or before the **Ending** date. It is not limited by the **Beginning** date, so older unreconciled postings can appear. Check each posting's date before marking it.

![Reconciliation entry showing statement details and selected unreconciled postings.](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Reconcile_Selections.png)

## Match statement transactions

Mark the checkboxes for postings that appear on the statement. The grid shows the posting **Date**, **Reference**, **Bank match** identifier when available, **Deposited** amount, and **Withdrawel** amount (the UI's spelling for withdrawals). The count below the grid shows the number of marked items. The totals panel shows the number and total amount of selected deposits and withdrawals, plus the **Difference**.

If matching transactions were staged from Bank Connections for the same account and statement date range, matching postings are checked automatically and a status message reports the result. Review the selected postings before saving. Bank-match links are saved only when the reconciliation is processed; matches that could not be applied remain staged.

![Reconciliation posting options with bank-match information and deposit and withdrawal totals.](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Reconcile_Options.png)

## Balance and save

The Difference is calculated as:

`Balance Start + Deposited - Balance End - Withdrawn`

The current entry window does not provide fields for entering interest income or service charges. For a new reconciliation, those adjustments are zero.

**Save reconciliation** is enabled when the account and both dates are set, the Difference is zero, at least one positive deposit or withdrawal is selected, and you have **Write Accounting** permission. Review the balances and selected postings, then select **Save reconciliation**. After a successful save, the entry window closes and the saved list refreshes.

## Review saved reconciliations

The saved reconciliation list shows the account, statement start and end dates, beginning and ending balances, deposits, and withdrawals. Select a saved reconciliation to open its details. Saved details are read-only. Users with **Delete Accounting** permission can use **Delete this Reconcile** in the details window; after confirmation, the reconciliation is deleted and its transactions become unreconciled.

![Saved reconciliation details with statement information and reconciled postings.](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Reconcile_Saved.png)

## Troubleshooting

- **No postings appear:** Confirm the selected account and **Ending** date. Only unreconciled postings dated on or before the ending date are listed.
- **Difference is not zero:** Recheck the statement balances and selected postings. The Difference must be zero before saving.
- **Save reconciliation is unavailable:** Confirm you have **Write Accounting** permission, the account and both dates are set, the Difference is zero, and at least one positive deposit or withdrawal is selected.
- **A staged bank match is missing:** Confirm the selected account and statement date range match the staged item. Review the status message; unresolved matches remain staged and are not linked until the reconciliation saves successfully.

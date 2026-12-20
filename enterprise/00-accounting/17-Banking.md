# Banking

Use the **Banking** area in Payables to connect organization bank accounts, map them to ledger cash accounts, and review bank transactions against ledger postings. Matches are saved for review but are finalized only when the related Statement Reconciliation is processed.

## Connect and map bank accounts

1. Open **Banking** and select **Connect Bank Account**.
2. In the secure Plaid window, choose your financial institution, complete its sign-in and authorization steps, then select the bank accounts to connect.
3. When the connection is saved, its institution and selected accounts appear under **Your Accounts**. If **Retry Saving Connection** appears, select it to finish saving before leaving the screen.
4. For each connected account, choose an active cash ledger account from its dropdown and select the adjacent save button. Confirm the status shows that the account is mapped. Map each bank account separately.

Only active cash ledger accounts are available for mapping. If none are available, the screen displays **No active cash accounts are available to map**; ask an accounting administrator to make an active cash account available. Only accounts on active connections with a ledger mapping can be reviewed in transaction matching. Use the refresh button in **Your Accounts** to reload connections and their mappings. For an active connection that needs bank-login attention, select **Reauthorize bank login** and follow the secure sign-in flow.

![Bank Connections showing a connected financial institution, linked accounts, ledger-account mappings, and connection controls](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Banking_Connections.png)

## Review bank transactions

Open the bank transaction review view from Banking. Select a mapped bank account and set **From Date** and **To Date**; both default to the current calendar month. Changing the account or either date reloads the bank transactions and posting candidates. The start date must be on or before the end date.

Select **Sync & Refresh Account** to sync the connection and reload its transactions. Syncing requires **Write Accounting** permission. The status text reports loading, sync, and match results. Use **Update Balances** to refresh the selected account's current bank balance and compare it with the ledger register balance. This is a current-balance comparison, not a statement balance or reconciliation; the comparison result is not currently displayed in the transaction review view.

The review has **Unmatched** and **Matched** tabs. The Unmatched grid shows transaction date, description, type, amount, suggested posting date and reference, posting amount, match confidence, and row actions. The Matched tab shows saved matches with transaction date, description, amount, and posting count. The saved-match count is shown above the tabs.

![Bank transaction review showing the account and date filters, sync and balance controls, and unmatched bank transactions with suggested ledger postings](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Banking.png)

## Match an unmatched transaction

In **Unmatched**, select **Match** for a transaction with a nonzero amount. The **Match Bank Transaction** window loads eligible ledger postings for the selected account and review date range. Search by posting details; optionally enter an exact posting amount, or leave the amount blank to include split postings. Select one or more postings. The selected postings must all be on the correct side (deposit or withdrawal) and their total must exactly equal the bank transaction amount. Confirm only when the dialog reports an exact match.

After confirmation, the transaction appears under **Matched**. This saves the match association; it does not yet finalize the ledger link. The match is finalized when you process the existing Statement Reconciliation for the account and statement period. See [Reconcile](16-reconcile.md) for the reconciliation workflow. Matching requires **Write Accounting** permission.

![Matched bank transactions showing saved matches and their associated ledger postings](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Banking_Matched.png)

## Match high-confidence transactions

Select **Match high-confidence** to review suggestions that meet all of these conditions:

- Match confidence is at least 95%.
- Bank transaction and ledger posting dates are the same.
- The posting amount exactly matches the bank transaction amount to the cent.
- The bank transaction and posting are each unique among the eligible suggestions.

Review the confirmation prompt before accepting the matches. Accepted matches are saved and move to **Matched**; they are finalized only through Statement Reconciliation. If no suggestions meet all the criteria, no matches are saved. This action requires **Write Accounting** permission.

## Other transaction actions

- **Ignore** removes an unmatched transaction from the review queue. It remains available for audit and can be restored from the review actions.
- **Create Journal Entry** opens the journal-entry workflow for an unmatched transaction, with the bank-account line and transaction amount filled in. If the system has no active suggested offset account, it opens **Select an offset account for this bank transaction**. Choose a vendor to use its configured expense account, or search for a ledger account by name, description, or account number and select it from the results. Turn on **Show Active Accounts Only** to limit the results to active accounts. The selected account fills the offset line; review the debit and credit amounts, then select **Process** to save the journal entry. If a suggested active offset account is available, it is filled in instead; verify it is appropriate before processing.
- **Unmatch** on a saved match removes that bank-to-ledger match association and makes the ledger postings available for matching again.

These transaction actions require **Write Accounting** permission.

![Offset-account selection dialog with vendor selection, ledger-account search results, and the active-account filter](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Banking_Offeset.png)

## Troubleshooting

- **No bank account is available for matching:** Confirm a connection is active and each bank account is mapped to an active cash ledger account in **Your Accounts**.
- **No transactions appear:** Confirm the selected mapped account and valid review date range. Use **Sync & Refresh Account** to sync and reload; check the status text for errors.
- **No high-confidence matches are saved:** Suggestions must meet the confidence, same-day, exact-amount, and uniqueness criteria. Use **Match** to search and select eligible posting(s) manually.
- **A manual match cannot be confirmed:** Ensure selected postings have the correct deposit/withdrawal direction and total exactly matches the transaction amount. Leave the optional amount filter blank when matching split postings.
- **A saved match is not yet reconciled:** This is expected. Saved matches are finalized only when the related Statement Reconciliation is processed.
- **A bank connection needs attention:** Select **Reauthorize bank login** for the active connection and complete the secure bank sign-in flow.

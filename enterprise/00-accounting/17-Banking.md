# Banking

Use the **Banking** tab to connect and map organization bank accounts, then review their transactions and suggested ledger postings. Transaction matches are staged for statement reconciliation; a staged match is not saved until the reconciliation is processed.

## Connect and map bank accounts

1. In **Your Accounts**, select **Connect Bank Account**.
2. In the secure Plaid window, choose your financial institution, complete its sign-in and authorization steps, then select the bank accounts to connect.
3. When the connection is saved, the selected accounts appear under **Your Accounts**. If **Retry Saving Connection** appears, select it to finish saving the connection before leaving the screen.
4. For each connected bank account, choose an active cash ledger account from its dropdown, then select the adjacent save button. Confirm the status changes to **Mapped to** the selected account. Map each bank account separately.

Only active cash ledger accounts are available for mapping. If none are available, the screen displays **No active cash accounts are available to map**; ask an accounting administrator to make an active cash account available. Only connected accounts with a ledger mapping are available for transaction review.

> **Screenshot placeholder — Connect and map bank accounts:** Show **Connect Bank Account**, a connected bank account with its ledger-account dropdown, save button, and mapping status. Mask institution and account names, account identifiers, and balances.

> **Screenshot placeholder — Banking transaction review:** Place a screenshot of the transaction review view showing the mapped bank-account selector, From Date and To Date, transaction grid, and available actions. Mask bank and merchant names, account identifiers, transaction IDs, posting references, and financial amounts.

## Choose an account and review period

1. Select a mapped bank account from the account list. Only accounts on active connections that have a ledger-account mapping are available.
2. Set **From Date** and **To Date**. They default to the current calendar month. Changing the account or either date reloads the transaction suggestions; the start date must be on or before the end date.
3. To sync the selected connection and reload its transactions, select the refresh icon (tooltip: **Sync & Refresh Account**). Syncing requires **Write Accounting** permission.

If no account is available, check **Bank Connections** for an active connection and a ledger mapping for the bank account.

## Review transactions and posting suggestions

The transaction grid is read-only. It shows:

| Column | Description |
| --- | --- |
| **Date** | Bank transaction date. |
| **Description** | Transaction description from the bank. |
| **Type** | Bank transaction type. |
| **Amount** | Bank transaction amount. |
| **Posted** | Ledger posting date, when a posting candidate is available. |
| **Ledger Posting** | Reference for the suggested ledger posting. |
| **Posting Amt** | Amount of the suggested ledger posting. |
| **Match** | Match confidence, displayed as a percentage. |
| **Actions** | Row actions for staging, ignoring, or creating a journal entry. |

Review the bank transaction and its suggested posting before staging a link. The **Stage** action is for transactions with a posting candidate. **Ignore** removes a transaction from the review queue; it remains available for audit and can be restored. **Create Journal Entry** opens the journal-entry workflow with the unmatched bank transaction's details.

> **Screenshot placeholder — Transaction candidates:** Show matched and unmatched transactions, the Ledger Posting and Match columns, and the row-action icons. Mask bank, merchant, and posting details and all amounts.

## Stage matches for reconciliation

Select **Stage Matches** to stage only unique, high-confidence suggestions: the confidence must be at least 95%, the bank transaction and posting dates must match, and their amounts must match to the cent. Review staged matches before continuing; this action does not save the links.

When matches are staged, use **Clear staged** to discard them or **Reconciliation** to open Statement Reconciliation. Confirm the selected postings and process the reconciliation there to save the links.

> **Screenshot placeholder — Staged matches:** Show the **Stage Matches**, **Clear staged**, and **Reconciliation** controls with at least one match staged. Mask transaction and account details and financial amounts.

## Update balances

**Update Balances** refreshes the selected bank account's current balance and compares it with the ledger register's current balance. This is a current-balance comparison, not a statement balance or a reconciliation.

## Troubleshooting and current behavior

- **No transactions appear:** Confirm the selected account is mapped, the date range is valid, and it includes transactions. The screen does not show sync or loading errors, so a failed load can also leave the grid empty.
- **No match is staged:** Automatic staging requires the high-confidence criteria above. Review other suggestions individually where row actions are enabled.
- **A row action appears disabled:** The current screen may not enable row actions reliably for candidate transactions. Use **Stage Matches** for eligible high-confidence matches or ask an accounting administrator to verify the screen.
- **No balance comparison appears:** **Update Balances** refreshes the balances, but the comparison result is not shown on this screen.

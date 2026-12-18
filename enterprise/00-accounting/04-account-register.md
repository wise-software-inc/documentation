# Account Register

Use the **Account Register** tab in Payables to review activity for a cash account. The register grid is read-only; selecting supported transaction rows opens their details.

![Account Register showing cash-account activity, date filters, transaction types, debits, credits, and balances](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Account_Regsiter.png)

## Choose an account and date range

- Choose a cash account from **Account**. When cash accounts are available, the register selects one automatically. Changing the account reloads its activity.
- The initial date range is the most recent 30 days, including today.
- Set **From** and **To**, then select **Apply** to load that date range. From must be on or before To.
- Select **All history** to clear both dates and load activity without a date limit.

## Read the register

Each row represents an account activity entry. The columns show:

| Column | Description |
|---|---|
| **Date** | Transaction date. |
| **Type** | Journal or transaction type. |
| **Reference** | Reference associated with the entry, when available. |
| **Description** | Entry description. |
| **Debit** | Amount debited to the cash account. |
| **Credit** | Amount credited to the cash account. |
| **Balance** | Account balance after the entry. |
| **Status** | Entry status, when available. |

The footer displays the opening and ending balances reported for the register results. If **Opening balance is inferred from the account's stored balance** appears, the opening amount is inferred rather than taken from a separately verified statement balance.

## Open a check or deposit

Select a deposit row to open its deposit details. Select a row with the type **Check**, **Payment**, or **Payments** to open its check details. Other transaction types do not open a detail window from the register. The grid itself does not allow editing.

![Check details opened from a Check, Payment, or Payments row in the Account Register](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Register_Check.png)

![Deposit details opened from a deposit row in the Account Register](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Register_Deposit.png)

## Add a check or deposit

Select the cash account that the check or deposit applies to, then choose **New Check** or **New Deposit** from the Payables quick actions. The selected register account is carried into the corresponding form. Complete and save the transaction there. You need accounting edit permission to create either transaction.

The register reloads when a check is added, removed, or voided, or when a deposit is added or deleted for its selected cash account.

## Transfer between cash accounts

Use **Transfer** in the Payables quick actions while viewing an active cash account. The selected register account is the source account.

1. Select **Transfer**.
2. Choose a different active cash account in **To**.
3. Enter a positive amount with up to two decimal places and the transaction date. Add a reference if needed.
4. Select **Save Transfer**.

The transfer is recorded as a balanced journal entry: the destination cash account is debited and the source account is credited. The source register reloads after the transfer is saved; select the destination account to view its side of the entry. You need **Write Accounting** permission, and the source and destination must be different active cash accounts.

This records the transfer in the accounting ledger. It does **not** initiate a money movement through a bank or Plaid. To review synced bank transactions, see [Banking](17-banking.md).

![Transfer form for recording a ledger transfer between two cash accounts](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Register_Transfer.png)

## Load older activity

The register loads entries in pages. The footer shows how many entries are displayed and the total available. To retrieve older entries, scroll to the bottom of the grid or select **Load older** when it appears.

With the initial date range, loading older entries first retrieves the rest of that range and then continues into older history. After you select **Apply** with a date range, additional pages stay within that range. After **All history**, additional pages remain within all history.

The register refreshes when checks are added, removed, or voided, when deposits are added or deleted, and after a cash account transfer is saved for the selected cash account.

## Troubleshooting

- **No cash accounts are available:** Ask an accounting administrator to check the cash-account setup and your access.
- **No activity is found:** Confirm the selected account and date range. If needed, select **All history**.
- **The date range is rejected:** Set From on or before To, then select **Apply**.
- **Older activity does not load:** Wait for the current load to finish, then try **Load older** or scroll to the bottom again. If it continues to fail, contact support with the selected account and date range.
- **Transfer is unavailable:** Confirm an active cash account is selected and that you have **Write Accounting** permission.

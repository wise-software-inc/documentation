# Account Register

Use the **Account Register** tab in Payables to review activity for a cash account. The register grid is read-only; selecting supported transaction rows opens their details.

> **Screenshot placeholder — Account Register:** Place a readable screenshot of the register here. Show the Account selector, From and To dates, Apply and All history controls, activity grid, and balance footer. Mask account names, references, descriptions, and financial details.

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

> **Screenshot placeholder — transaction details:** Place a screenshot showing a selected deposit or check/payment entry and the resulting details window. Mask account, vendor/payee, reference, and financial information.

## Load older activity

The register loads entries in pages. The footer shows how many entries are displayed and the total available. To retrieve older entries, scroll to the bottom of the grid or select **Load older** when it appears.

With the initial date range, loading older entries first retrieves the rest of that range and then continues into older history. After you select **Apply** with a date range, additional pages stay within that range. After **All history**, additional pages remain within all history.

The register refreshes when checks are added, removed, or voided, or when deposits are updated or deleted for the selected cash account.

## Troubleshooting

- **No cash accounts are available:** Ask an accounting administrator to check the cash-account setup and your access.
- **No activity is found:** Confirm the selected account and date range. If needed, select **All history**.
- **The date range is rejected:** Set From on or before To, then select **Apply**.
- **Older activity does not load:** Wait for the current load to finish, then try **Load older** or scroll to the bottom again. If it continues to fail, contact support with the selected account and date range.

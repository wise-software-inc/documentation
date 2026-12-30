# Accounting Dashboard

The Accounting Dashboard gives you an at-a-glance view of payables and other accounting information. Use the tabs across the top to move between the dashboard and the Accounting work areas. This is separate from the Activities Dashboard, which focuses on daily work such as service stops, work orders, reminders, and tasks.

![Accounting Dashboard showing accounting navigation and summary panels](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Dashboard.png)

## Navigate Accounting

The tabs across the top of the screen open these areas:

| Tab | Use |
|---|---|
| **Dashboard** | View the accounting summary and dashboard panels described below. |
| **Invoices** | Open vendor invoices. See [Invoices](02-invoices.md). |
| **Account Register** | Review activity for a cash account. See [Account Register](04-account-register.md). |
| **Sales Tax** | Open sales tax information. See [Sales Tax](08-sales-tax.md). |
| **Ledgers** | Open ledger information. See [Ledgers](10-ledgers.md). |
| **Reconcile** | Open account reconciliation. See [Reconcile](16-reconcile.md). |
| **Banking** | Open banking features. This tab appears only when Banking is enabled for the organization. See [Banking](17-banking.md). |

## Summary cards

The cards summarize the vendor invoices and account balances loaded for the dashboard:

- **Total Payables** — total amount due on the vendor invoices shown, with the invoice count.
- **Overdue** — amount due on invoices past their due date, the number of overdue invoices, and overdue amount as a percentage of total payables. The color changes from green to orange at 5% and to red at 10%.
- **DPO** — an approximate days-to-pay indicator. The current calculation estimates it from total payables and expense debits, using expenses as a cost proxy over a fixed 30-day period; it is not an average calculated from payment history. The displayed target is **30–60 days**. The card is orange below 30 days, green from 30 through 60 days, and red above 60 days.
- **Current Ratio** — current assets divided by current liabilities. The displayed target is **greater than 1.5**. The card is red below 1.0, orange from 1.0 to below 1.5, and green at 1.5 or higher.
- **Cash Coverage** — cash-account balances compared with total payables, displayed as a percentage. At 100%, cash equals total payables; below 100%, the card shows the percentage shortfall. The card is red below 50%, orange from 50% to below 100%, and green at 100% or higher.

![Accounting Dashboard summary cards for payables, overdue invoices, DPO, current ratio, and cash coverage](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Dashboard_KPI.png)

**Before using these indicators:** The colors and thresholds describe the current display, not an approved payment policy. DPO displays zero when expense debits are zero or negative. Cash Coverage displays zero when total payables are zero or negative. In those cases, check the underlying balances rather than interpreting zero as a payment interval or cash shortage.

**Cash Coverage tooltip:** The tooltip mentions interest payments, but the calculation uses total payables. Do not use this card to measure interest coverage. Confirm the figures with Accounting before making payment decisions.

## Dashboard panels

- **Aging Analysis** groups vendor-invoice balances by due date: current/not past due, **1–30 Days**, **31–60 Days**, **61–90 Days**, and **90+ Days** past due.

![Aging Analysis panel grouping vendor invoice balances by overdue period](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Dashboard_Aging.png)

- **Liabilities** breaks down positive balances across Accounts Payable, Credit Cards, Loans, Payroll, Sales Tax, and Other liabilities. Categories without a positive balance are not shown.


![Liabilities panel showing balances by liability category](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Dashboard_Liabilites.png)


- **Undeposited Funds** shows an amount and count. The panel notes that depositing these funds improves cash position.

![Undeposited Funds panel showing an amount and count](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Dashboard_Undeposited.png)

- **Balance Sheet** shows total Assets, Liabilities, and Equity, along with the D/E Ratio and whether Assets balance with Liabilities plus Equity.

![Balance Sheet panel showing assets, liabilities, equity, and debt-to-equity ratio](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Dashboard_BalanceSheet.png)


- **Top Vendors** ranks up to ten vendors by the amount currently owed on their invoices. It may show no chart when there is no vendor data to plot.

![Top Vendors panel ranking vendors by outstanding invoice balances](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Dashboard_TopVendors.png)


The dashboard can extend below the visible area. Use the vertical scrollbar to view any panels farther down the page.

## Guides for other Accounting tabs

- [Invoices](02-invoices.md)
- [Account Register](04-account-register.md)
- [Sales Tax](08-sales-tax.md)
- [Ledgers](10-ledgers.md)
- [Reconcile](16-reconcile.md)
- [Banking](17-banking.md)

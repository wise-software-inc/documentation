# Vendor Invoice History

The **Invoices** tab combines vendor invoice history and payments. Review invoices, open or edit invoice details, and pay one or more invoices for the same vendor from this tab.

![Vendor Invoice History grid in the Payables Invoices tab](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Vendor_Invoices.png)

> **Screenshot placeholder - Invoices tab:** Replace or update the screenshot to show the current invoice grid, including the **Open only** filter, Pay checkboxes, **Pay** button, and paging controls. Mask vendor names, invoice numbers, and financial amounts.

## Review the invoice list

The grid displays these read-only invoice details:

| Column | Description |
|---|---|
| **Invoice** | Vendor invoice number. |
| **Reference** | Reference value recorded for the invoice. |
| **Vendor** | Vendor name. |
| **Date** | Invoice date. |
| **Due Date** | Date the invoice is due. |
| **Paid** | Amount paid toward the invoice. |
| **Status** | The invoice's current status. |
| **Outstanding** | Remaining unpaid balance. The grid footer sums the outstanding balances. |
| **Invoice total** | Total amount of the invoice. |

Select **Open only** to show invoices with an outstanding balance. Invoices load in pages; use **Previous** and **Next** to navigate. The page indicator shows the current page.

## Open, edit, or delete an invoice

Double-click a row to open its details, or select **Edit** to open the invoice for editing in a separate **Vendor Invoice** window. The window title includes the invoice number.

![Vendor Invoice editor showing invoice details for viewing or editing](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Vendor_Invoice.png)

Use the trash-can action in the invoice row to delete that invoice. Deletion requires **Delete Accounting** permission. If you do not have permission, the application reports that the invoice cannot be deleted. After a successful deletion, the invoice is removed from the list.

## Add a vendor invoice

1. Select the **Add** quick action while on the **Invoices** tab. Creating an invoice requires **Write Accounting** permission.
2. In **Vendor Selection**, choose the vendor for the invoice.
3. Enter the invoice **Date** and **Due Date**. For a new invoice, Date defaults to today and Due Date defaults to the last day of the current month.
4. Enter the vendor's **Invoice #** and, if applicable, the **Order #**.
5. Add charge lines in the **Charges** grid. Enter an account number in **Number** and choose the matching account from account search. Enter a **Comment** and **Amount** for each charge line.
6. Confirm the charges total is greater than zero, then select **Save**. The invoice needs at least one charge line and a positive total to save.

![Vendor Selection dialog for choosing the vendor when adding a new vendor invoice](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Vendor_Selection.png)

![New Vendor Invoice editor showing invoice dates, invoice and order numbers, charge lines, and Save](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Vendor_Invoice.png)

## Pay vendor invoices

1. Select the **Pay** checkbox for each invoice you want to include. Only unpaid or partially paid invoices with an outstanding balance can be selected. A payment can include invoices for one vendor only; the selection summary identifies the vendor and number of invoices selected.
2. Select **Pay** to open the payment window. The first available cash account and a check payment are selected by default. The payment date defaults to today, and the check number is populated from the configured sequence when available.
3. In **Invoice allocations**, confirm which invoices are selected and adjust each **Payment amount** if needed. Amounts must be positive, no greater than the invoice's outstanding balance, and have no more than two decimal places. The **Payment total** updates for selected invoices.
4. Choose **Check** or **Credit Card** as the payment type. For checks, confirm the cash account, check number, and optional **Memo**; choose **Do not print**, **Single Stub**, or **Double Stub**. **Do not print** is the default. For credit-card payments, select a **Card vendor**.
5. Select **Process payment**. Payment processing requires **Write Accounting** permission. A check payment creates a check; if **Single Stub** or **Double Stub** is selected, the check is printed after processing. Credit-card payments do not use the check fields.

After a successful payment, the window closes, the selection clears, and the invoice list reloads.

![Pay Vendor Invoices window showing invoice allocations, payment options, and payment total](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Vendor_Payment.png)

## Troubleshooting

- **An invoice cannot be selected:** Only payable invoices with an outstanding balance can be selected.
- **Invoices from another vendor cannot be selected:** A single payment can cover invoices for one vendor only. Clear the current selection before selecting invoices from a different vendor.
- **Pay is unavailable:** Select at least one payable invoice and make sure you have **Write Accounting** permission.
- **Process payment is unavailable:** Check that at least one selected payment amount is valid and positive. Check payments also require a cash account and check number; credit-card payments require a card vendor.
- **Invoices do not appear:** Use **Open only** to change the filter, or navigate to another page. The list displays a busy indicator while loading.

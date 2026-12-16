# Pay Invoices

The **Pay Invoices** tab records payments against unpaid invoices for one vendor. Select the invoices to include, review the payment details, and process the payment. The **Pay Amount** field is read-only.

> **Screenshot placeholder — Pay Invoices:** Place a screenshot of the tab after a vendor is selected. Show the open-invoice grid, payment options, Pay Total, and Process action. Mask vendor names, invoice numbers, account names, check numbers, and financial amounts.

## Select a vendor and invoices

1. Select the **Add** quick action to open the vendor-selection window.
2. Choose a vendor. The screen loads that vendor's unpaid invoices and displays the vendor balance.
3. Select the checkbox beside each invoice to include in the payment.

The invoice grid is labeled **Open Inoices** in the current screen. Its columns show:

| Column | Description |
| --- | --- |
| **Date** | Invoice date. |
| **Due Date** | Invoice due date. |
| **Invoice** | Invoice number. |
| **Amount Due** | Current unpaid balance. |
| **Pay Amount** | Amount assigned for payment; it defaults to the full amount due and is read-only. |
| Selection checkbox | Whether the invoice is included in this payment. |

This screen pays the full amount due for each selected invoice; the **Pay Amount** field cannot be edited. **Pay Total** updates to show the combined amount due for selected invoices.

> **Screenshot placeholder — Vendor and invoice selection:** Show the vendor picker and the selected vendor's open invoices, including the selection checkboxes and Pay Amount column. Mask vendor and invoice details and all amounts.

## Review payment details

The payment options include:

| Field | Description |
| --- | --- |
| **Date** | Payment date; defaults to the current date. |
| **Cash Account** | Account used for the payment. The first available cash account is selected by default. |
| **Type** | Choose **Check** or **Credit Card**. **Check** is selected by default. |
| **Check #** | Check number for check payments; populated from the configured check-number sequence when available. |
| **Memo** | Optional reference for a check payment. |
| **Print** | For check payments, choose **Do not print**, **Single Stub**, or **Double Stub**. **Do not print** is selected by default. |
| **Card Vendor** | Appears when **Credit Card** is selected. |

The current screen exposes a Credit Card option and Card Vendor field, but its ViewModel does not show how the selected card vendor is used during processing. Confirm the card-payment procedure with your accounting administrator before relying on that option.

> **Screenshot placeholder — Payment options:** Show the payment date, cash account, payment type, check details, print choice, and Pay Total. If documenting the Credit Card option, include its Card Vendor field in a separate screenshot. Mask all account, check, vendor, and financial data.

## Process the payment

1. Confirm the vendor, selected invoices, payment date, cash account, and payment type.
2. Verify that **Pay Total** is greater than zero.
3. Select the **Process** quick action. Payment processing requires **Write Accounting** permission.
4. For a check payment, selecting **Single Stub** or **Double Stub** prints the check after processing. Choosing **Do not print** records the payment without opening the print report.

After a successful payment, the form is cleared. Select **Add** to start a payment for another vendor.

## Troubleshooting

- **No invoices appear:** Confirm that the selected vendor has unpaid invoices.
- **Process is unavailable:** Select at least one invoice with a positive amount due and confirm that you have **Write Accounting** permission.
- **No cash account is available:** Ask an accounting administrator to verify that a cash account is configured.

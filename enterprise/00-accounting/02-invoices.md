# Vendor Invoice History

The **Invoices** tab shows the Vendor Invoice History grid. Use it to review vendor invoice details and amounts due. Select an invoice row to open that invoice in a separate window.

![Vendor Invoice History grid listing invoice numbers, references, vendors, dates, payments, statuses, and amounts due](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Vendor_Invoices.png)

## Review the invoice list

The grid displays these read-only columns:

| Column | Description |
|---|---|
| **Invoice** | Vendor invoice number. |
| **Reference** | Reference value recorded for the invoice. |
| **Vendor** | Vendor name. |
| **Date** | Invoice date. |
| **Due Date** | Date the invoice is due. |
| **Paid** | Amount paid toward the invoice. |
| **Status** | The invoice's current status. |
| **Due** | Amount still due. The grid footer sums the Due amounts. |

## Open an invoice

Select an invoice row to open its details in a separate **Vendor Invoice** window. The window title includes the invoice number.

![Vendor Invoice window showing the details of a selected invoice](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_Vendor_Invoice.png)

## Delete an invoice

Use the trash-can action in the invoice row to delete that invoice. Deletion requires the **Delete Accounting** permission. If you do not have permission, the application reports that the invoice cannot be deleted. After a successful deletion, the invoice is removed from the list.

## Loading invoices

The list loads when you open the **Invoices** tab. A busy indicator appears while records are loading. The application retrieves invoices in batches until the full result is loaded; a large history may take longer to appear.

To pay vendor invoices, use the [Pay Invoices](11-pay-invoices.md) tab.

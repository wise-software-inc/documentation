# Vendor Invoice History

The **Invoices** tab shows the Vendor Invoice History grid. Use it to review vendor invoice details and amounts due. Select an invoice row to open that invoice in a separate window.

> **Screenshot placeholder — Vendor Invoice History:** Place a readable screenshot of the Invoices tab here. Show the grid headers and the Due total in the footer. Mask vendor names, invoice numbers, references, dates, and financial amounts.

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

> **Screenshot placeholder — Vendor Invoice window:** Place a screenshot of the window opened from an invoice row here. Show where the invoice number appears in the title and mask all vendor and financial information.

## Delete an invoice

Use the trash-can action in the invoice row to delete that invoice. Deletion requires the **Delete Accounting** permission. If you do not have permission, the application reports that the invoice cannot be deleted. After a successful deletion, the invoice is removed from the list.

## Loading invoices

The list loads when you open the **Invoices** tab. A busy indicator appears while records are loading. The application retrieves invoices in batches until the full result is loaded; a large history may take longer to appear.

To pay vendor invoices, use the [Pay Invoices](11-pay-invoices.md) tab.

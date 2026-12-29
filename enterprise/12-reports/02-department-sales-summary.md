# Department Sales Summary

Use **Department Sales Summary** to review invoice and credit memo line activity grouped by department for selected dates and stores. For department setup and store availability, see [Company Setup > Departments](../18-company/02-departments.md). To assign departments to invoice and credit memo lines, see [Invoices](../02-billing/02-invoice.md) and [Credit](../02-billing/06-credit.md).

> **Screenshot placeholder — Department Sales Summary:** Show the report with its date controls, department filter, store selections, summary grid, detail grid, and Print/Export buttons. Mask department and store names, document numbers, descriptions, and financial amounts.

## Run the report

1. Open **Reports**, select the **Sales** report group, and choose **Department Sales Summary**.
2. Set the **Start** and **End** dates, or use **Day**, **Month**, **Quarter**, or **Year** to choose a date range.
3. Select the stores to include. All available stores are selected by default. At least one store must be selected; the report supports up to 100 stores and a date range up to 366 days.
4. Select **Refresh** to load the report. The initial result includes all departments, including **Unassigned** lines. After loading, use the department filter to narrow results, then select **Refresh** again.

The summary grid groups activity by **Department** and shows **Lines**, **Gross Sales**, **Discounts**, **Net Sales**, and **Tax**. Select a summary row to filter the detail grid, which shows **Date**, **Document**, **Store**, **Department**, **Description**, **Qty**, **Net Sales**, **Tax**, and **Return**. The detail is for review; it does not open the underlying document.

Invoice lines are included by invoice date and credit memo lines by credit transaction date. Credits appear as negative sales and tax. Credit-line discounts are currently reported as zero. The report uses line amounts and does not include header-level shipping or other invoice-level amounts, so department totals may not equal invoice totals. Payments are not assigned to departments or included in this report.

## Print or export

Select **Print** for print preview or **Export** to export the summary grid to Excel. These actions print or export the summary grid, not the detail grid.

## Troubleshooting

- **No results:** Check the selected dates and stores, then refresh. Lines without a department appear under **Unassigned**.
- **A department is missing from the filter:** The filter options are populated from report results. Confirm that the department has activity for the selected dates and stores.

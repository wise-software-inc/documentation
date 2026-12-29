Selecting Reports from the main menu on the left of the dashboard will take you to the reports area. For reward points activity, balances, and inventory earnings, see the [Reward Activity report guide](01-reward-activity.md).

For department configuration, see [Departments](https://docs.wisesoftwareinc.com/enterprise/company/departments). To assign a department to a billing line, see [Invoices](https://docs.wisesoftwareinc.com/enterprise/billing/invoice) or [Credit](https://docs.wisesoftwareinc.com/enterprise/billing/credit).

# COMPANY FINANCIALS

![](https://cdn.realsgii2.dev/wise-software-docs/image_1.4f55ba02.png)

# INVENTORY

![](https://cdn.realsgii2.dev/wise-software-docs/image_2.671e206e.png)

# PAYROLL

![](https://cdn.realsgii2.dev/wise-software-docs/image_3.df25e78a.png)

# RECEIVABLES

![](https://cdn.realsgii2.dev/wise-software-docs/image_4.ce9e65cd.png)

# RETAIL

![](https://cdn.realsgii2.dev/wise-software-docs/image_5.95ad6c2d.png)

# SALES

![](https://cdn.realsgii2.dev/wise-software-docs/image_6.896ae99a.png)

# SCHEDULING

![](https://cdn.realsgii2.dev/wise-software-docs/image_7.f9c20ff2.png)

# COSTING

![](https://cdn.realsgii2.dev/wise-software-docs/image_8.804d2d89.png)

## Department Sales Summary

The **Department Sales Summary** report shows sales and credit memo activity by department for selected dates and stores. It is available from the **Sales** reports area.

> **Screenshot placeholder — Department Sales Summary:** Place a screenshot of the report with its date controls, department filter, store selections, summary grid, detail grid, and Print/Export buttons. Mask department and store names, document numbers, descriptions, and all financial amounts.

### Run the report

1. Open **Reports**, select the **Sales** report group, and choose **Department Sales Summary**.
2. Set the **Start** and **End** dates, or use **Day**, **Month**, **Quarter**, or **Year** to choose a date range.
3. Select the stores to include. All available stores are selected by default. At least one store must be selected; the report supports up to 100 stores and a date range up to 366 days.
4. Select **Refresh** to load the report. The initial result includes all departments, including **Unassigned** lines. After loading, use the department filter to narrow results, then select **Refresh** again.

The summary grid groups activity by **Department** and shows **Lines**, **Gross Sales**, **Discounts**, **Net Sales**, and **Tax**. Select a summary row to filter the detail grid, which shows **Date**, **Document**, **Store**, **Department**, **Description**, **Qty**, **Net Sales**, **Tax**, and **Return**. The detail is for review; it does not open the underlying document.

Invoice lines are included by invoice date and credit memo lines by credit transaction date. Credits appear as negative sales and tax. Credit-line discounts are currently reported as zero. The report uses line amounts and does not include header-level shipping or other invoice-level amounts, so department totals may not equal invoice totals. Payments are not assigned to departments or included in this report.

Select **Print** for print preview or **Export** to export the summary grid to Excel. These actions export/print the summary, not the detail grid.

- **No results:** Check the selected dates and stores, then refresh. Lines without a department appear under **Unassigned**.
- **A department is missing from the filter:** The filter options are populated from report results. Confirm that the department has activity for the selected dates and stores.

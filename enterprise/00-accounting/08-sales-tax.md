# Sales Tax

Use the **Sales Tax** tab in Payables to review unpaid tax amounts by tax authority and record a payment. Starting a payment requires **Write Accounting** permission.

> **Screenshot placeholder — Sales Tax tab:** Place a readable screenshot of the Sales Tax tab here. Show the **Tax Details** form and **Sales Tax History** grid. Mask tax authority names, check numbers, dates, and financial amounts.

## Start a sales tax payment

1. Select **Add** in the Payables quick actions. The payment form is enabled and unpaid tax amounts load for the selected End Date.
2. Review **Start Date**, which defaults to today and is used as the payment date.
3. Review **End Date**, which defaults to the last day of the current month. Changing End Date reloads the unpaid tax items for that date.
4. Choose a **Cash Account**. The first available cash account is selected by default.
5. Review the rows in **Sales Tax History**. Each row represents a tax authority and shows its **Check Number**, **Amount Owed**, and **Amount** to pay. The Amount initially matches Amount Owed.
6. If paying a different amount, edit the row's **Amount**. The **Amount** field in Tax Details is read-only and shows the sum of the row amounts.

> **Screenshot placeholder — payment entry:** Place a screenshot after Add has loaded the unpaid tax items. Show Start Date, End Date, Cash Account, the editable Amount column, and the total Amount field. Mask all sensitive data.

## Process the payment

When the total Amount is greater than zero, select **Process** in the Payables quick actions. The workflow creates check entries for the listed tax authorities using the entered amounts and records the sales tax payment history. After processing, the entry form is cleared.

The form also displays a **Print Checks** option, selected by default. In the current implementation, this setting does not control the check entries created by Process. Confirm your organization's check-printing procedure with an accounting administrator.

## If the form or tax items are unavailable

- If **Add** does not enable the form, ask an administrator to verify that you have **Write Accounting** permission.
- If no unpaid tax items appear, check the selected End Date and contact an accounting administrator if you expected amounts to be due.
- If the Process action does not complete, verify that the total Amount is greater than zero and that a Cash Account is selected.

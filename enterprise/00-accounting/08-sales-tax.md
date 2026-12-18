# Sales Tax

Use the **Sales Tax** tab in Payables to review recorded sales-tax payments and start a new payment. Viewing the history does not require the payment form. Creating a payment requires **Write Accounting** permission.

![Sales Tax History grid listing payment dates, tax authorities, cash accounts, and amounts](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_SalesTax.png)

## Review payment history

The **Sales Tax History** grid lists recorded payments, newest first. Each row shows the **Transaction Date**, **Paid To**, **Cash Account**, and total **Amount**. Select a row to open **Sales Tax Payment Details**, which shows the transaction date, cash account, total paid, and amounts paid to each tax authority.

![Sales Tax Payment Details showing the transaction date, cash account, total paid, and amounts paid to each tax authority](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_SalesTax_Paid.png)

## Pay sales tax

1. Select **Add** in the Payables quick actions to open **Pay Sales Tax**. The transaction date defaults to today, **Unpaid Through** defaults to the last day of the current month, and the first available cash account is selected.
2. Choose the **Cash Account** to use for payment. Change **Unpaid Through** if needed; the list of unpaid tax amounts reloads for that date.
3. Review each tax authority's **Check Number** and **Amount Owed**. Enter a check number and the **Payment Amount** for every authority you are paying. Payment Amount initially matches Amount Owed; you can edit it for a partial payment or leave an authority unpaid by setting its payment amount to zero.
4. Optionally enter a **Reference**. Check **Total Payment** to confirm the sum of the payment amounts.
5. Select **Pay Sales Tax**. The button is available when the transaction date, unpaid-through date, and cash account are set, the total payment is greater than zero, and each payment amount above zero has a check number.

Processing creates a separate check for each tax authority with a positive payment amount, using the check number entered for that row. The payment is also added to Sales Tax History with the combined total. After successful processing, the payment window closes and the history list refreshes.

![Pay Sales Tax form showing payment dates, cash account, reference, total payment, and tax-authority payment amounts](https://wiselibrary.blob.core.windows.net/docs/Windows/Accounting_SalesTax_Payment.png)

## Troubleshooting

- **Add does not open the payment form:** Verify that you have **Write Accounting** permission.
- **No unpaid tax amounts appear:** Check the **Unpaid Through** date. Contact an accounting administrator if you expected tax to be due.
- **Pay Sales Tax is unavailable:** Confirm a cash account and both dates are set, at least one payment amount is greater than zero, and every positive payment amount has a check number.

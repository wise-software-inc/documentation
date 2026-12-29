# Reward Activity
, reverals
Use **Reward Activity** to review customer rewards activity over a selected date range. The report shows a transaction-level activity grid, inventory earning detail, and summary figures for earning, redemption, and balances. For reward setup and payment workflows, see [Customer Rewards](../02-billing/05-customer-rewards.md).

> **Screenshot placeholder — Reward Activity report:** Show the date controls, activity grid, inventory earnings, and earning/redemption summary panels. Mask customer names, invoice numbers, inventory names, store names, and point totals.

## Run the report

1. Open **Reports**, select the **Sales** report group, and open **Reward Activity**.
2. Set the **Start** and **End** dates, or use **Day**, **Month**, **Quarter**, or **Year** to choose a preset range.
3. Select **Refresh** to load the report. Use **Previous** and **Next** to page through the activity entries.

The current report screen provides date controls and date presets. Activity rows include the date, activity type, customer, store, inventory item, invoice, points in, points out, and description.

## Read the results

The inventory table breaks down **Gross**, **Reversals**, and **Net** earned points by inventory item. The summary panels show:

- **Points Earned:** net earned, gross earned, earning reversals, participating customers, and period flow ratio.
- **Redemption Activity:** net redeemed, gross redeemed, outstanding points, deficits, and estimated spendable value.

The period activity totals and balance totals have different scopes:

- **Gross earned** is the total points awarded during the selected period, before earned-point reversals. **Earning reversals** are points removed from prior awards, such as when returns or a reopened paid invoice invalidate earned points. **Net earned** subtracts those reversals from gross earned.
- **Gross redeemed** is the total points spent in reward redemptions during the selected period, before subtracting points restored by redemption reversals. **Net redeemed** subtracts those restorations.
- **Outstanding points** is the sum of customers' positive reward balances as of the report cutoff. It reflects the balance at that date, not just activity in the selected period.
- **Deficits** is the combined amount of customers' negative balances, shown as a positive figure. Deficits are reported separately rather than subtracted from outstanding points; a customer deficit can occur when points are reversed after they were spent.

Outstanding points and estimated spendable value are customer-wide balance measures as of the report cutoff, not balances owned by a store. If historical balance coverage or conversion-rate data is incomplete, the spendable valuation may be unavailable. Do not treat incomplete history as lifetime activity or infer dates for legacy entries without a reliable timestamp.

For account-specific transaction history, open the customer **Dashboard** and select **History** beside the reward-points balance. The customer history window currently loads up to its first 100 entries; use this report when you need a date-range view and paging.

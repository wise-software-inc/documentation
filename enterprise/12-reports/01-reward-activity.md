# Reward Activity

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

The period flow ratio compares net redeemed points with net earned points for the selected period. It is not a cohort conversion rate and can exceed 100% when customers redeem points earned before the selected period. It is shown as **N/A** when net earnings are not positive.

Outstanding points and estimated spendable value are customer-wide balance measures as of the report cutoff, not balances owned by a store. If historical balance coverage or conversion-rate data is incomplete, the spendable valuation may be unavailable. Do not treat incomplete history as lifetime activity or infer dates for legacy entries without a reliable timestamp.

For account-specific transaction history, open the customer **Dashboard** and select **History** beside the reward-points balance. The customer history window currently loads up to its first 100 entries; use this report when you need a date-range view and paging.

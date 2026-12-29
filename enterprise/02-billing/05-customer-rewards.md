# Customer Rewards

Customer Rewards records points earned from eligible inventory purchases and points redeemed toward invoice balances. Point balances and activity are maintained by BillingAPI; editing a customer profile or reward level does not directly change an earned or spent balance.

For report filters and activity summaries, see [Reward Activity](../12-reports/01-reward-activity.md). For configuring reward levels, see [Customer Settings > Reward Levels](../04-customers/22.3-rewards.md).

## Configure a reward program

### Set up reward levels

1. Open **Customer Settings** and select **Rewards**.
2. Select **Add** to create a level, or select a level to edit it.
3. Enter the level's name and description and set its **Multiplier**, then save. A customer with no reward level or a nonpositive multiplier does not earn points.
4. Open the customer's account and assign the appropriate reward level. Changing a customer's level affects future eligible earnings; it does not erase their existing points.

### Set points on inventory items

Edit an inventory item and enter its **Reward points per unit**. Use zero for an item that should not earn points. Points are configured per unit; the customer's reward-level multiplier is applied during earning. New inventory items default to zero points unless configured otherwise.

The Billing payment screen also uses a points-per-dollar conversion rate. If the rate is missing or invalid, reward redemption cannot be calculated; contact your administrator rather than estimating a cash value for points.

> **Screenshot placeholder — Reward level and item points:** Show the Customer Settings Rewards tab and an inventory item's Reward points per unit field. Mask customer and inventory details.

## How customers earn points

Points are earned when an eligible invoice transitions from an outstanding balance to fully paid. Creating or editing an invoice, an estimate, or a draft does not earn points. A partial payment does not earn points until the invoice is fully settled.

The award uses the item points per unit, the customer's reward multiplier, and the invoiced quantity. When an invoice uses both points and other tenders, only the portion funded by non-points tenders contributes to earning. A fully points-funded purchase earns no points. The system records reward activity with the settlement; do not calculate or enter a manual balance adjustment to compensate for an expected award.

Returns, voids, and reversals can create corresponding reward ledger activity. They do not rewrite the original history entry. For unusual or legacy transactions, use the customer history and Reward Activity report for review rather than inferring missing activity from invoice dates or descriptions.

## Redeem points on an invoice payment

1. Open the customer's **Payment** screen and select the customer. Review the open invoices and available reward points.
2. Choose **Reward Points** as the **Payment Type**. The payment form displays the available points, maximum spendable points and value, allowed point increments, and the dollar value applied. If the conversion rate is unavailable, the screen explains that redemption cannot be calculated.
3. Enter the whole number of points to redeem. Stay within the displayed maximum and use the displayed increment. The preview shows the value applied and the invoice balance remaining.
4. Allocate the payment to the intended open invoice or invoices. Reward value cannot exceed the selected invoices' remaining balances; it cannot create cash change or an overpayment credit.
5. Select **Process** and wait for confirmation. On success, the application reports the points spent and refreshed balance. If the result is still being resolved, retry the same pending payment as directed; do not create a replacement reward payment or apply another tender until the result is known.

If an invoice still has a balance after the points payment, process the remainder separately using an available non-reward payment type. Other payment types remain available if reward redemption is unavailable.

> **Screenshot placeholder — Redeem reward points:** Show the Payment screen with Reward Points selected, available points, increment guidance, dollar preview, and open invoice allocation. Mask customer, invoice, and balance details.

## Review a customer's balance and history

On the customer **Dashboard**, select **History** next to the reward-points balance. The history window shows the current points, estimated spendable value when available, history coverage date, opening balance, and activity such as points in/out, running balance, inventory, invoice, store, and description.

Older history may have no trustworthy date. The coverage date indicates the period represented by the detailed history; do not interpret older undated entries as dated transactions or treat partial history as a complete lifetime statement. The current customer history window loads up to its first 100 entries. Use [Reward Activity](../12-reports/01-reward-activity.md) for a date-range report and paging.

> **Screenshot placeholder — Customer reward history:** Show the customer Dashboard balance and history window. Mask customer, invoice, inventory, and store details.

## See also

- [Payments](04-payment.md) — applying payments to open invoices.
- [Invoices](02-invoice.md) — creating and managing invoices.
- [Reward Activity report](../12-reports/01-reward-activity.md) — review reward activity and report summaries.

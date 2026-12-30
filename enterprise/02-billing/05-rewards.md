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

## Returns and reversals

Reward reversals are recorded as new history entries; they do not edit or delete the original earning or redemption. The two main reversal cases are different:

- **Reversing earned points:** If a return reverses items from a reward-earning purchase, the points earned for the returned quantity are reversed. A partial return reverses only the attributable portion, and repeated returns cannot reverse more than the original award. If a payment reversal or void reopens a paid invoice, its outstanding award is reversed once. If that invoice is later fully paid again, the new settlement may earn a new award.
- **Restoring redeemed points:** If a reward-points payment is voided or reversed through the authorized payment-reversal workflow, restore the points spent in that original payment, using its original conversion—not today's rate. For a mixed-tender refund, the points-funded share is restored as points and the money-funded share returns to its original tender. Restored points are not cash.

A merchandise return reverses points earned on returned items; it does not, by itself, restore points that were separately spent on a reward payment. Legacy awards without reliable invoice-line links are not guessed and may need review. If an authorized reversal removes points that have already been spent, the balance can become negative; further redemption is blocked until the balance is positive. The estimated spendable value changes with the current balance and is calculated using the configured points-to-dollar rate and allowed redemption increment. A negative balance has no spendable value; the estimate is not cash owed or a guaranteed refund, and it may be unavailable when the conversion rate is not configured.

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

> **Screenshot placeholder — Customer reward history:** Show the customer Dashboard balance and history window with an earning and a reversal entry. Mask customer, invoice, inventory, and store details.

## See also

- [Payments](04-payment.md) — applying payments to open invoices.
- [Invoices](02-invoice.md) — creating and managing invoices.
- [Reward Activity report](../12-reports/01-reward-activity.md) — review reward activity and report summaries.

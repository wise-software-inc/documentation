# Sales Orders

> Draft for release verification. Confirm these steps in the deployed desktop app before publication.

Use **Sales Orders** to check an existing order or review one awaiting a back-office decision. You do not need to select a customer first. To approve a customer quote instead, start in [Billing > Estimate](../../enterprise/02-billing/08-estimate.md).

## Open an order

1. Obtain the **Sales Order UID** from the person requesting the review. The lookup works across customers, but it does not list all orders or search by customer name.
2. Open **Sales Orders**, paste the UID into **Sales Order UID** and select **View order**. If the button is unavailable, check that you copied the complete identifier, not an estimate or invoice number.
3. In **Sales Order Details**, check the status, creation date and **Order total**. Under **Line items**, compare **Qty** with **Fulfilled** for each description. For example, if Qty is 5 and Fulfilled is 3, two units remain. The grid is read-only.
4. Check **Linked invoices** before requesting a new invoice. Use **Back** to look up another order.

[SCREENSHOT NEEDED: Sales Order UID lookup and details showing line quantities and linked invoices. Use a sample order and mask identifiers.]

## Approve or reject a pending order

**Back-office review** requires the BackOffice role and an order pending back-office review. Wait for loading to finish. If actions remain unavailable, check the order status and your access before trying again.

- **Approve without fulfillment:** If no work is required, leave **Requires fulfillment** clear and select **Approve**.
- **Approve with fulfillment:** Select **Requires fulfillment**, choose an active **Work order template**, then select **Approve**. If no suitable template is available, ask the scheduling administrator to check the templates. Do not clear the requirement just to continue.
- **Reject:** Enter a **Rejection reason** of 1 to 2,000 characters, excluding surrounding spaces, and select **Reject**. Explain what needs correction.

Wait for **Review completed** and check the updated status. If the decision was not confirmed, select **Back** and reopen the same UID. Verify that the order still needs review before retrying.

[SCREENSHOT NEEDED: Pending back-office review showing the fulfillment choice, template selector and rejection reason using fictitious data.]

## Check fulfillment and invoicing

Approval, fulfillment and payment are separate. Use the order's origin to decide what to check next.

| Origin | Expected invoice timing |
|---|---|
| Desktop estimate without fulfillment | Approval creates and links an invoice. |
| Desktop estimate requiring fulfillment | The invoice follows completed fulfillment. Check outstanding line quantities before investigating a missing invoice. |
| Retail point-of-sale transaction | The sale already has an invoice. The order links that invoice; do not issue another for the same sale. |

For a related work order, check its [tasks and scheduling](../../enterprise/04-customers/20-work-orders.md). A template does not reserve a technician's time. Check the [invoice](../../enterprise/02-billing/02-invoice.md) for payment details. If the expected link is missing after fulfillment, ask Billing to investigate the order UID before creating a manual charge.
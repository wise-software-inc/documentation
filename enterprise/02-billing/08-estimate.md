# Estimate

Use **Billing > Estimate** to quote products or services. Confirm the customer, line descriptions, quantities, prices and taxes before saving. Saving a draft does not create a sales order.

![Estimate editor](https://wiselibrary.blob.core.windows.net/docs/Windows/Estimate.png)

# Email
Use **Email** to send the quote. Check email history for the delivery record and the estimate for its status. A successful email can move a new or draft estimate to **Sent**. Sending an approved estimate again does not replace **Approved** with **Sent**. Printing alone does not mark the estimate sent.

![](https://cdn.realsgii2.dev/wise-software-docs/image_30.66db37c3.png)


# Convert
These steps apply when the desktop conversion action opens **Approve Estimate**. Conversion approves the estimate and creates a sales order. It is not a shortcut for making a second invoice.

1. Open the accepted estimate, review the final amount and save your changes. Choose the approval quick action.
2. If no fulfillment is needed, leave **Fulfillment is required** clear. If work must be completed first, select it and choose the appropriate **Work-order template**. If the template is missing, select **Cancel** and check with Scheduling.
3. Select **Submit** once. Check the estimate status and the [Billing Dashboard](00-dashboard.md). Without fulfillment, approval creates and links the invoice immediately. With fulfillment, the invoice is created after fulfillment is complete.
4. If approval fails or the result is unclear, reopen the estimate and check its status and linked invoice before trying again. Do not manually invoice an approved estimate while fulfillment is outstanding.

[SCREENSHOT NEEDED: Approve Estimate dialog with fulfillment enabled, template selector, Submit and Cancel. Use sample data.]

# Billing note

Choose a billing note to include with the estimate. Manage the available notes in [Billing Settings](https://docs.wisesoftwareinc.com/enterprise/billing/settings/billing-notes).

# Work Order
Selecting a template is not the same as scheduling an appointment. Review the resulting [work order tasks](../04-customers/20-work-orders.md) for assignments and dates. If you have the sales order UID, use [Sales Orders](../20-sales-orders/00-review.md) to check fulfilled quantities and linked invoices.

# Online
When emailing out estimates you can include a link to give the customer the ability to approve the estimate online. Note that your email template may not have that link by default, if that is the case then please reach out to us to help getting that setup.

![](https://wiselibrary.blob.core.windows.net/docs/Windows/OnlineEstimate.png)

After online acceptance, check the estimate status and related records before taking any desktop approval action. Do not assume acceptance means an invoice has already been created or paid. You can configure an [approval alert](https://docs.wisesoftwareinc.com/enterprise#alerts).


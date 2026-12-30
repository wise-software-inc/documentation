# Purchasing Dashboard

Open **Purchasing > Dashboard** to find purchase orders (POs). Use **Ready to Receive** when a delivery arrives, **Partial** for orders with earlier receipts, or **Overdue** to follow up with vendors. Return to **All Orders** if you cannot find a PO.

[SCREENSHOT NEEDED: Purchasing Dashboard with status filters and a sample partial order. Mask vendor names, order numbers and amounts.]

## Purchase Orders

1. Check [Vendors](02-vendors.md) for the supplier first. Return to **Dashboard** and choose **Add New** to start a PO. On the Vendors tab, the same button creates a vendor instead.
2. Select the vendor and verify the **Location**, **Date** and shipping method. Check the delivery address before adding items.
3. Search for each product. In **Purchase Order Items**, check the product, quantity, cost and amount against the vendor quote.
4. To change an existing order, open it from the dashboard instead of creating a second PO. Review any earlier receipts before changing quantities. Verify that the order appears with the expected items before sending it to the vendor.

## Receiving

Have the packing slip and any shipping charges for this delivery ready. Receiving records stock that actually arrived, not everything still on order.

1. Open the PO and choose **Receive this PO Into Inventory**. Confirm the vendor and destination.
2. Enter the quantity delivered **this time** in **Receiving**, using the PO's purchase unit. Leave undelivered lines at zero. If you use **Toggle Receiving**, check every line before proceeding.
3. For serialized items, open **Serials** and enter one number per tracked unit. For example, if one case contains six individually tracked items and two cases arrived, enter **2** in Receiving, not 12. Inventory tracks **12** items. If serialized, those items need 12 distinct serial numbers.
4. Before selecting **Receive**, open **Landed Costs**. Enter **Freight**, **Taxes** and **Other** for this shipment only. Review the affected products and total, then select **Process**. The costs apply when you receive the shipment. Do not charge the full PO freight again on a later shipment.
5. Review **Create Bill**. Select it to request a vendor invoice with this receipt. If Accounting has already entered the bill, check with them before requesting another. Receiving is not a vendor payment.
6. Check quantities, serials and costs, then select **Receive** once. Verify the receipt in **Receipt History**. For a partial delivery, reopen the same PO for the next shipment and enter only the newly delivered quantities and charges.

[SCREENSHOT NEEDED: Partial receipt showing Order, Receiving, Serials, Landed Costs, Create Bill and Receive with fictitious data.]

## Receipt History

Open the PO, choose **Receipt History** and select **Refresh**. Compare the receipt date, quantity, value, tax and other charges with the packing slip. Review the SKU, unit cost and serial numbers in the receipt details. If you requested a bill, also check [Accounting > Invoices](https://docs.wisesoftwareinc.com/enterprise/accounting/invoices).

If the result is unclear, check history **before retrying**. If the receipt appears but the bill does not, ask Accounting to review the invoice rather than receiving the stock a second time.








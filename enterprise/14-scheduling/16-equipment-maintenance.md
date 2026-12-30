# Equipment Maintenance

Use Equipment Maintenance to book services for a customer's saved equipment, manage service offerings, and review service records. Filter Cleaning is the initial service offering; the available options for booking come from the Maintenance Catalog.

## Choose the right activity

- For a service on a specific saved item, start in **Customers > Equipment**. The equipment's **Serviced** date alone does not book a visit.
- A Route Stop is a visit on a route. A service sheet records work at a visit. Neither takes the place of an equipment booking.
- Use [Dispatch](https://docs.wisesoftwareinc.com/enterprise/scheduling/dispatch) for Work Order tasks. Linking a booking to a Route Stop or Work Order does not replace the step of completing the Equipment Service itself.

## Book a service for customer equipment

1. Open the customer and edit the equipment that needs service. Confirm the equipment is saved and its **Location** is set to the service address. The service booking requires both a saved equipment record and a selected address.
2. In **Schedule Service**, select **Add Maintenance**.
3. In the **Maintenance** form, select a **Service Type**. Choose a technician if one should be assigned, then enter the **Service Start** date and time. The time is interpreted for the service address.
4. Review the quoted price. If price adjustment is enabled for your account, enter an authorized override. Add any service notes that should accompany the booking.
5. To create a repeating booking, turn **Repeat** on. Choose **Weekly** or **Monthly**, set the interval, and choose the applicable days. Monthly recurrence is based on the Service Start date. Choose whether the series has no end date, ends on a date, or ends after a number of occurrences.
6. Select **Save**. The application confirms when the service booking is created. Saving a booking does not mark the service as completed.

[SCREENSHOT NEEDED: Add Maintenance with Service Type, technician, Service Start, quote and Repeat. Use fictitious customer, equipment, technician and pricing data.]

## Find a booked service on the employee schedule

### WPF Employee Dashboard

After booking, the service appears in the assigned employee's **Activities** list on **Employee Dashboard** for the selected schedule dates. It is sorted by scheduled start time with route stops and Work Order tasks. Its type is **Equipment Service**; the activity row also shows the service/equipment label, customer, location, scheduled interval, and status. A service must be assigned to that employee to appear in their list.

Select the activity row to open its details. For a scheduled service, select **Start work** to mark it In Progress. After the start is confirmed, review or adjust the actual start and end times, add completion notes, and select **Mark work done**. Actual times use the service address's time zone. The end time initially defaults to the start time plus the booked service duration. If eligible, you can also select and save an available Route Stop or Work Order association before completing the service.

If the job is missing, check the technician and scheduled date in **Scheduling > Maintenance**. If the booking was not assigned, contact the dispatcher rather than creating a duplicate. **Employees > Scheduling** sets weekly hours, not individual assignments.

If the app displays **Retry start** or **Retry completion**, use that action on the same service. The completion fields may be locked while the previous attempt is pending. Check the service status before entering any additional work.

[SCREENSHOT NEEDED: WPF Activities list and equipment service details showing status, scheduled interval and completion controls. Mask customer and employee details.]

### Enterprise OS dashboard and Activities

In Enterprise OS, assigned equipment services appear alongside Route Stops and Work Order tasks in **Dashboard > Next Activity** and **Activities > Jobs** for the selected technician and local service day. Activities are ordered by scheduled start time. Tap a service to open its details and mark the work done. Completed and skipped services may remain in the activity lists as completed work; cancelled and rescheduled services are not included.

## Invoice after service completion

Booking a service does not create its invoice. Once the service is **Completed**, the billing request may still show **Pending**. Select **Refresh** in **Scheduling > Maintenance** and check again for the invoice reference. Do not complete the work again or create a second charge because the reference has not appeared.

To check the billing result, open the service in Scheduling's **Maintenance** tab and review its **Billing Status** and invoice reference. Billing status describes delivery of the billing request, not whether the invoice has been paid. Opening the read-only history details does not create or retry an invoice.

## View service history for one piece of equipment

Open the equipment record and select **Service History**. The read-only list shows the service, scheduled local time, status, and billing status. Use **Previous** and **Next** to page through the results. Save the equipment before opening its service history; unsaved equipment cannot have service records.

[SCREENSHOT NEEDED: Equipment Service History and paging controls with sample records.]

## Manage service offerings

1. Open **Scheduling** and open its **App Bar**. Choose **Settings**, then select **Maintenance Catalog**.
2. To add an offering, select the **Add** button in Scheduling Settings. To edit an existing offering, select its row in the catalog.
3. Enter or review its **Code**, **Name**, **Description**, **Default Price**, **Default Duration (minutes)** and **Active** status, then select **Save**. Check the offering's name, price, taxable status and active status in the list.

If you cannot add or edit an offering, ask an administrator to check your access to the Maintenance Catalog. Include the exact permission message shown on your screen.

[SCREENSHOT NEEDED: Maintenance Catalog list and offering editor with sample prices.]

## Review service history in Scheduling

Open the **Maintenance** tab in Scheduling to review service records across customers. To filter the list, enter a customer name and select **Search**. If several customers match, select the intended customer from the results; select **Clear** to remove the filter. Use **Previous** and **Next** to move through the results.

The list shows the service, customer, equipment, scheduled local time, service status, and billing status. Select a row to open its details. The detail window is read-only and can show scheduled and actual times, assignments or related route/work-order records, price and discount, notes, and an invoice reference when available. Times in this detail view use the service address's time zone.

The manager history detail is read-only. To request a reassignment, reschedule or cancellation, give the dispatcher the customer, equipment, scheduled time and current status. Do not create a replacement booking until the original has been checked. Employees start and complete work from their activity details, not from history.

[SCREENSHOT NEEDED: Maintenance tab with customer filter, results and read-only service details. Mask customer, equipment, technician and invoice information.]

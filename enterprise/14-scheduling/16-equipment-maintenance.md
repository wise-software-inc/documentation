# Equipment Maintenance

Use Equipment Maintenance to book services for a customer's saved equipment, manage service offerings, and review service records. Filter Cleaning is the initial service offering; the available options for booking come from the Maintenance Catalog.

## Book a service for customer equipment

1. Open the customer and edit the equipment that needs service. Confirm the equipment is saved and its **Location** is set to the service address. The service booking requires both a saved equipment record and a selected address.
2. In **Schedule Service**, select **Add Maintenance**.
3. In the **Maintenance** form, select a **Service Type**. Choose a technician if one should be assigned, then enter the **Service Start** date and time. The time is interpreted for the service address.
4. Review the quoted price. If price adjustment is enabled for your account, enter an authorized override. Add any service notes that should accompany the booking.
5. To create a repeating booking, turn **Repeat** on. Choose **Weekly** or **Monthly**, set the interval, and choose the applicable days. Monthly recurrence is based on the Service Start date. Choose whether the series has no end date, ends on a date, or ends after a number of occurrences.
6. Select **Save**. The application confirms when the service booking is created. Saving a booking does not mark the service as completed.

> **Screenshot placeholder — Equipment service booking:** Show the Add Maintenance form with Service Type, technician, Service Start, quoted price, notes, and repeat options. Mask customer and equipment names, technician details, and pricing.

## Find a booked service on the employee schedule

### WPF Employee Dashboard

After booking, the service appears in the assigned employee's **Activities** list on **Employee Dashboard** for the selected schedule dates. It is sorted by scheduled start time with route stops and Work Order tasks. Its type is **Equipment Service**; the activity row also shows the service/equipment label, customer, location, scheduled interval, and status. A service must be assigned to that employee to appear in their list.

Select the activity row to open its details. For a scheduled service, select **Start work** to mark it In Progress. After the start is confirmed, review or adjust the actual start and end times, add completion notes, and select **Mark work done**. Actual times use the service address's time zone. The end time initially defaults to the start time plus the booked service duration. If eligible, you can also select and save an available Route Stop or Work Order association before completing the service.

### MAUI dashboard and Activities

In the MAUI client, assigned equipment services appear alongside Route Stops and Work Order tasks in **Dashboard > Next Activity** and **Activities > Jobs** for the selected technician and local service day. Activities are ordered by scheduled start time. Tap a service to open its details and mark the work done. Completed and skipped services may remain in the activity lists as completed work; cancelled and rescheduled services are not included.

> **Screenshot placeholder — Employee equipment-service activity:** Show an Equipment Service in the WPF Employee Dashboard Activities list, with its scheduled interval and status. Mask customer, employee, equipment, and address details.

## Invoice after service completion

Booking a service does not create its invoice. When an employee marks the work done and the service is confirmed as **Completed**, ServiceAPI records completion and queues the billing request together. A background worker delivers that request to BillingAPI, which creates the service charge and returns invoice references. This processing is asynchronous, so the billing status may first show **Pending**; the invoice reference appears when delivery succeeds.

To check the billing result, open the service in Scheduling's **Maintenance** tab and review its **Billing Status** and invoice reference. Billing status describes delivery of the billing request, not whether the invoice has been paid. Opening the read-only history details does not create or retry an invoice.

## View service history for one piece of equipment

Open the equipment record and select **Service History**. The read-only list shows the service, scheduled local time, status, and billing status. Use **Previous** and **Next** to page through the results. Save the equipment before opening its service history; unsaved equipment cannot have service records.

> **Screenshot placeholder — Equipment service history:** Show the Service History tab with a few records and the paging controls. Mask customer and equipment names and any identifying details.

## Manage service offerings

1. Open **Scheduling** and open its **App Bar**. Choose **Settings**, then select **Maintenance Catalog**.
2. To add an offering, select the **Add** button in Scheduling Settings. To edit an existing offering, select its row in the catalog.
3. Enter or review its **Code**, **Name**, **Description**, **Default Price**, **Default Duration (minutes)**, and **Active** status, then select **Save Offering**. The catalog grid shows each offering's code, name, default price, and active status.

Catalog changes require Scheduling Settings permission. If you cannot add or edit an offering, ask an administrator to review your permissions.

> **Screenshot placeholder — Maintenance Catalog:** Show the catalog list and an offering editor. Mask any tenant-specific prices or offering details.

## Review service history in Scheduling

Open the **Maintenance** tab in Scheduling to review service records across customers. To filter the list, enter a customer name and select **Search**. If several customers match, select the intended customer from the results; select **Clear** to remove the filter. Use **Previous** and **Next** to move through the results.

The list shows the service, customer, equipment, scheduled local time, service status, and billing status. Select a row to open its details. The detail window is read-only and can show scheduled and actual times, assignments or related route/work-order records, price and discount, notes, and an invoice reference when available. Times in this detail view use the service address's time zone.

The manager history detail is read-only: it does not change status, reschedule or cancel a service, change assignments, or complete work. Employees start and complete services from their Employee Dashboard activity details or the MAUI activity detail. Billing status describes billing delivery; it does not indicate whether an invoice has been paid.

> **Screenshot placeholder — Scheduling service history:** Show the Maintenance tab with the customer filter, service-history list, and a selected service's details. Mask customer, equipment, technician, and invoice information.
